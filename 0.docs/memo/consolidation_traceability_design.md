# トレーサビリティ・データ管理設計の検討

## 1. 要件の整理

### 1-1. トレーサビリティが必要な場面

連結決算の作業中に「この数字はどこから来たのか？」と問われる場面は大きく3つ。

| 場面 | 誰が | 何を辿りたいか | 要求される応答速度 |
|---|---|---|---|
| **HITL承認** | 担当者 | エージェントが自動生成した仕訳の根拠データ。「この消去仕訳の元になった内部取引データはどれか」 | 即座（同一画面内で完結） |
| **マネージャーレビュー** | レビュアー | 連結精算表や連結FSの任意の数値から、それを構成する個社データ＋連結修正仕訳への分解。「連結BSの売掛金500は、どの会社のいくらとどの消去仕訳の結果か」 | 数クリック以内 |
| **監査法人対応** | 監査人 | 任意の連結修正仕訳について、計算根拠・入力データ・承認記録・変更履歴の一式。「のれん償却額の計算過程を見せてほしい」 | 資料としてエクスポート可能 |

### 1-2. トレーサビリティの方向

```
【逆方向（ドリルダウン）】
  連結FS上の数値
    → どの連結科目の集計か
      → どの個社データ ＋ どの連結修正仕訳の合算か
        → 個社データの場合：パッケージのどのシートのどのセルか
        → 仕訳の場合：どのルール/ロジックが、どの入力データから生成したか
          → 入力データはどのパッケージのどのセルから取得したか

【順方向（インパクト分析）】
  パッケージの特定セルの値が変わったら
    → どの連結修正仕訳に影響するか
      → 連結FSのどの科目のいくらが変わるか
```

逆方向はレビュー・監査用、順方向は修正時の影響範囲把握用。両方向をサポートする必要がある。

---

## 2. データモデルの設計方針

### 2-1. 核心原則：全数値にIDと出自を持たせる

連結決算で扱うすべての数値を「ただの数字」ではなく「出自情報付きのデータポイント」として管理する。

```
DataPoint {
  id:          UUID          // このデータポイントの一意識別子
  value:       Decimal       // 数値
  currency:    String        // 通貨（換算前の場合）
  source_type: Enum          // PACKAGE_CELL / JOURNAL_ENTRY / CALCULATED / MANUAL_INPUT
  source_ref:  SourceRef     // 出自の詳細（後述）
  created_at:  Timestamp     // 生成日時
  created_by:  ActorRef      // 生成者（エージェント or 人間）
  version:     Int           // バージョン（修正があった場合にインクリメント）
}
```

この `DataPoint` が全データの最小単位となり、すべてのデータフロー上の数値がこの構造で保持される。

### 2-2. 5つのエンティティとその関係

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────┐
│ SourceCell   │────▶│  NormalizedData  │────▶│ JournalEntry │
│ (パッケージ  │  取込み │  (正規化済み     │  参照  │ (連結修正    │
│  の生セル)   │  ・変換 │   個社データ)    │       │  仕訳)       │
└─────────────┘     └──────────────────┘     └──────────────┘
                                                     │
                           集計                       │ 集計
                            ▼                        ▼
                    ┌──────────────────────────────────┐
                    │       ConsolidatedLineItem       │
                    │   (連結精算表/連結FSの各行)       │
                    └──────────────────────────────────┘
                                    │
                                    │ 組替え・集約
                                    ▼
                    ┌──────────────────────────────────┐
                    │       DisclosureItem             │
                    │   (開示資料上の表示科目/注記数値)  │
                    └──────────────────────────────────┘
```

以下、各エンティティの設計。

---

#### Entity 1: SourceCell（パッケージの生データ）

パッケージから取り込んだ「セル単位」の元データ。改変せず保持する。

```
SourceCell {
  id:             UUID
  package_id:     UUID       // どのパッケージファイルか
  company_id:     String     // どの子会社か
  period:         String     // 対象期間（例："2026Q4"）
  sheet_name:     String     // Excelシート名
  cell_address:   String     // セル座標（例："C15"）またはフィールドパス
  raw_value:      String     // 生の値（数値・文字列問わず）
  parsed_value:   Decimal?   // パース後の数値（数値セルの場合）
  label_context:  String     // 周辺のラベル情報（行ヘッダ・列ヘッダ等）
  imported_at:    Timestamp
  file_hash:      String     // 元ファイルのハッシュ（改竄検知用）
}
```

**設計意図**:
- `cell_address` と `sheet_name` を保持することで、レビュー時に「元のExcelのここ」と指し示せる
- `label_context` はLLMがスキーマ推論する際の材料にもなり、レビュー時の文脈表示にも使える
- `file_hash` で「このデータはこのファイルから取り込まれた」ことを証明できる（監査対応）
- 生データは改変しない。正規化は次のエンティティで行う

---

#### Entity 2: NormalizedData（正規化済み個社データ）

SourceCellを連結科目体系にマッピングし、通貨換算を適用した後のデータ。

```
NormalizedData {
  id:               UUID
  company_id:       String
  period:           String
  account_code:     String     // 連結科目コード（標準CoA）
  account_name:     String     // 連結科目名
  statement_type:   Enum       // BS / PL / SS / CF
  amount:           Decimal    // 報告通貨換算後の金額
  original_amount:  Decimal    // 換算前の現地通貨金額
  exchange_rate:    Decimal?   // 適用為替レート
  rate_type:        Enum?      // CR / AR / HR（取得時レート）

  // リネージ
  source_cell_ids:  List<UUID>    // 元のSourceCell（複数セルの合算の場合あり）
  mapping_rule_id:  UUID          // 適用した科目マッピングルールのID
  adjustment_ids:   List<UUID>?   // 会計方針調整仕訳のID（適用された場合）
}
```

**設計意図**:
- `source_cell_ids` で「この正規化データはパッケージのどのセルから来たか」を辿れる
- `mapping_rule_id` で「どのマッピングルールが適用されたか」が分かる。マッピングの誤りを発見した場合に、同じルールが適用された全データを特定できる
- `original_amount` + `exchange_rate` を保持することで、為替換算の検証が可能

---

#### Entity 3: JournalEntry（連結修正仕訳）

連結修正仕訳。1つの仕訳に複数の明細行（debit/credit）を持つ。

```
JournalEntry {
  id:              UUID
  entry_number:    String      // 仕訳番号（人間が参照しやすい連番）
  period:          String
  entry_type:      Enum        // CAPITAL_ELIMINATION / INTERCOMPANY_DEBT /
                               // INTERCOMPANY_TRANSACTION / UNREALIZED_PROFIT /
                               // TAX_EFFECT / FX_TRANSLATION / POLICY_ADJUSTMENT /
                               // MANUAL_CORRECTION / AUDIT_ADJUSTMENT
  description:     String      // 仕訳の説明（例：「A社→B社 売上仕入消去」）
  
  lines: List<JournalLine> {
    line_id:        UUID
    account_code:   String     // 連結科目コード
    debit:          Decimal?
    credit:         Decimal?
    company_id:     String?    // 影響を受ける子会社（あれば）
    segment_id:     String?    // セグメント（あれば）
  }

  // リネージ（これが最重要）
  generation_method:  Enum     // RULE_ENGINE / LLM_ASSISTED / MANUAL
  rule_id:            UUID?    // 適用したルールのID（ルールエンジン生成の場合）
  input_data_refs:    List<InputDataRef>  // この仕訳の計算に使用した入力データ群
  calculation_trace:  JSON     // 計算過程の記録（後述）

  // ワークフロー
  status:           Enum       // DRAFT / PENDING_REVIEW / APPROVED / REJECTED
  created_by:       ActorRef   // エージェント or 人間
  reviewed_by:      ActorRef?
  approved_by:      ActorRef?
  approved_at:      Timestamp?
  review_comments:  List<Comment>?
}
```

```
InputDataRef {
  ref_type:    Enum           // NORMALIZED_DATA / JOURNAL_ENTRY / PARAMETER / EXTERNAL
  ref_id:      UUID           // 参照先のID
  role:        String         // この入力がどういう役割か
                              // （例："売上側金額", "仕入側金額", "持分比率", "実効税率"）
  value_used:  Decimal        // 実際に使用した値（スナップショット）
}
```

**設計意図**:
- `input_data_refs` がトレーサビリティの心臓部。仕訳の各金額が「何のデータを使って計算されたか」をすべて記録する
- `role` フィールドにより、単にIDを記録するだけでなく「この値はこの計算でこういう役割だった」と説明できる
- `value_used` で計算時点の値をスナップショットとして保持する。元データが後から修正された場合に「この仕訳は修正前の値で計算された」ことが分かる
- `calculation_trace` に計算過程をJSON形式で保持する（次節で詳述）

---

#### Entity 4: ConsolidatedLineItem（連結精算表の行）

連結精算表の各セル。「個社合計＋連結修正仕訳＝連結残高」の構造を保持。

```
ConsolidatedLineItem {
  id:              UUID
  period:          String
  account_code:    String
  statement_type:  Enum        // BS / PL / SS / CI / CF

  // 金額の内訳（これ自体がトレーサビリティ）
  components: List<Component> {
    component_type:  Enum      // SUBSIDIARY_DATA / CONSOLIDATION_JOURNAL
    ref_id:          UUID      // NormalizedData.id or JournalEntry.id（の明細行ID）
    company_id:      String?
    amount:          Decimal
  }

  // 集計結果
  subsidiary_total:     Decimal   // 個社合計
  adjustment_total:     Decimal   // 連結修正仕訳合計
  consolidated_amount:  Decimal   // 連結残高
}
```

**設計意図**:
- `components` リストにより、連結残高を「個社Aの100 ＋ 個社Bの200 − 消去仕訳JE-005の50 ＝ 250」のように完全分解できる
- これがレビュー画面で「数字をクリックすると内訳がドリルダウンで見える」体験の基盤

---

#### Entity 5: DisclosureItem（開示資料上の数値）

開示資料（決算短信・有報）上の各数値。連結精算表からの組替え・丸めを経たもの。

```
DisclosureItem {
  id:                UUID
  document_type:     Enum       // SHORT_FORM / SECURITIES_REPORT / NOTE
  section:           String     // セクション（例："連結BS", "注記-セグメント情報"）
  item_label:        String     // 表示ラベル（例："売掛金及び契約資産"）
  display_value:     String     // 表示値（丸め後、単位変換後の文字列。例："12,345百万円"）
  raw_value:         Decimal    // 丸め前の正確な値

  // リネージ
  source_line_ids:   List<UUID>    // ConsolidatedLineItem.id（複数科目を集約する場合）
  rounding_rule:     String        // 適用した丸めルール（例："百万円未満切捨て"）
  prior_period_ref:  UUID?         // 前期の対応するDisclosureItem（前期比較用）
}
```

**設計意図**:
- 開示資料上の「12,345百万円」という表示から、丸め前の正確な値を経て、連結精算表の科目に辿り着ける
- `source_line_ids` が複数なのは、表示科目が複数の連結科目を束ねることがあるため（例：「売掛金及び契約資産」＝売掛金＋契約資産）

---

### 2-3. Calculation Trace（計算過程の記録）

JournalEntryの `calculation_trace` に格納するJSON。レビュー時に「どう計算されたか」を再現するための記録。

```json
// 例：棚卸資産の未実現利益消去
{
  "task_id": "4-3-5",
  "task_name": "棚卸資産の未実現利益消去",
  "calculation_steps": [
    {
      "step": 1,
      "description": "期末棚卸資産のうちグループ内仕入品の特定",
      "inputs": [
        {"ref_id": "nd-xxx", "role": "B社の棚卸資産残高", "value": 500},
        {"ref_id": "nd-yyy", "role": "うちA社からの仕入品", "value": 200}
      ],
      "output": {"description": "内部仕入品残高", "value": 200}
    },
    {
      "step": 2,
      "description": "未実現利益率の算定",
      "inputs": [
        {"ref_id": "nd-zzz", "role": "A社→B社の売上高", "value": 1000},
        {"ref_id": "nd-www", "role": "A社の売上原価", "value": 800}
      ],
      "formula": "(売上高 - 売上原価) / 売上高",
      "output": {"description": "利益率", "value": 0.20}
    },
    {
      "step": 3,
      "description": "未実現利益額の算定",
      "formula": "内部仕入品残高 × 利益率",
      "output": {"description": "未実現利益額", "value": 40}
    }
  ]
}
```

**設計意図**:
- 単に「入力」と「出力」だけでなく、「計算の過程」を段階的に記録する
- 各stepが入力データへの参照を持つため、任意のstepから元データにジャンプできる
- `formula` フィールドで人間が計算ロジックを一目で理解できる
- LLMが生成した仕訳の場合は `generation_method: LLM_ASSISTED` となり、LLMのプロンプト・レスポンスも別途保存してリンクする

---

## 3. リネージの実装パターン

### 3-1. リネージグラフ

上記のエンティティ間の参照関係は有向非巡回グラフ（DAG）を構成する。

```
SourceCell ──→ NormalizedData ──→ JournalEntry ──→ ConsolidatedLineItem ──→ DisclosureItem
    │                │                  │                    │
    │                │                  │                    │
    └── file_hash    └── mapping_rule   └── rule_id          └── rounding_rule
        (原本証明)       (マッピング根拠)    (ルール根拠)          (丸め根拠)
```

このDAGを永続化する方法は以下の選択肢がある。

| 方式 | 概要 | 長所 | 短所 |
|---|---|---|---|
| **RDB + 外部キー** | 通常のRDBでエンティティ間をFKで接続 | 実装がシンプル、既存技術で対応可 | 多段の辿りにJOINが多くなりパフォーマンス劣化 |
| **RDB + リネージテーブル** | 別途 `lineage_edges(from_id, to_id, edge_type)` テーブルを持つ | 任意の深さの辿りが可能、グラフクエリ的に使える | テーブル設計が増える |
| **グラフDB（Neo4j等）** | エンティティをノード、参照をエッジとして格納 | 多段辿りのクエリが自然に書ける | 技術スタックの追加、運用コスト |
| **RDB + マテリアライズドパス** | 各DataPointに「ルートからのパス」を文字列で保持 | 逆方向の辿りが高速 | パス更新の整合性管理が複雑 |

**推奨: RDB + リネージテーブル**。グラフDBは過剰で、単純なFKだけでは辿りが煩雑。リネージテーブルを1つ追加することでバランスが取れる。

```
lineage_edges {
  id:           UUID
  from_entity:  String     // エンティティ種別（例："source_cell"）
  from_id:      UUID
  to_entity:    String     // エンティティ種別（例："normalized_data"）
  to_id:        UUID
  edge_type:    String     // 関係の種類（例："parsed_from", "mapped_to", "input_for"）
  metadata:     JSON?      // 補足情報（例：適用したマッピングルール）
}
```

### 3-2. スナップショットとバージョニング

連結決算では「修正→再計算」が繰り返し発生する。パッケージの修正、監査法人指摘による仕訳修正など。
修正前の状態に戻れること、および修正前後の差分を示せることが必要。

**方針: イベントソーシング的アプローチ**

- 全エンティティは「上書き」ではなく「新バージョンの追加」で更新する
- 各エンティティに `version` と `supersedes` （前バージョンのID）を持たせる
- 「最新版」はビュー/クエリで取得し、過去バージョンも全て保持する
- 仕訳の場合は `status` の遷移（DRAFT → APPROVED → SUPERSEDED）で管理

```
例：パッケージ修正の波及
1. SourceCell v1 (raw_value: 100)
     → NormalizedData v1 (amount: 100)
       → JournalEntry v1 (消去額: 100)
         → ConsolidatedLineItem v1

2. パッケージ修正 → SourceCell v2 (raw_value: 120)
     → NormalizedData v2 (amount: 120)  ← v1をsupersedes
       → JournalEntry v2 (消去額: 120)  ← v1をsupersedes
         → ConsolidatedLineItem v2      ← v1をsupersedes

差分表示: v1→v2で消去額が100→120に変動（+20）
```

---

## 4. UIへの要件（データ設計が支えるべき体験）

UIデザインの詳細は後回しでよいが、「データ設計が何を可能にすべきか」は先に定義しておく。

### 4-1. 必須UI体験 5つ

#### UX-1: 数値ドリルダウン

| 項目 | 内容 |
|---|---|
| **場面** | レビュアーが連結BSの「売掛金 5,000」をクリック |
| **期待される挙動** | 内訳がポップオーバーまたはサイドパネルで表示される。「A社 2,000 + B社 1,800 + C社 1,500 − 内部消去 △300 ＝ 5,000」 |
| **さらにドリルダウン** | 「内部消去 △300」をクリック → 仕訳JE-012の詳細表示 → 入力データ（A社→B社の売掛金300）→ パッケージのセル座標 |
| **データ要件** | ConsolidatedLineItem.components が正確に保持されていること |

#### UX-2: 仕訳の根拠表示

| 項目 | 内容 |
|---|---|
| **場面** | HITL承認画面で、エージェントが生成した仕訳を確認する |
| **期待される挙動** | 仕訳の横に「計算根拠」パネルが表示され、calculation_traceの各ステップが人間が読める形式で展開される。各ステップの入力値をクリックするとソースデータにジャンプできる |
| **データ要件** | JournalEntry.calculation_trace と input_data_refs が正確に記録されていること |

#### UX-3: 変更インパクトのハイライト

| 項目 | 内容 |
|---|---|
| **場面** | パッケージの修正再提出を取り込んだ後、どこに影響が波及したかを確認する |
| **期待される挙動** | 変更されたSourceCellから波及するNormalizedData → JournalEntry → ConsolidatedLineItem → DisclosureItem がハイライト表示される。各地点で変更前後の差額が表示される |
| **データ要件** | リネージグラフ（順方向探索）+ バージョニング（前後比較） |

#### UX-4: 前期比較

| 項目 | 内容 |
|---|---|
| **場面** | 分析的手続やレビュー時に、前期との比較を行う |
| **期待される挙動** | 連結FSの各科目に前期の金額と増減額・増減率が併記される。増減が大きい科目をクリックすると、増減の要因分解が表示される（例：A社の売上増加+500、B社の新規連結+300、消去仕訳の変動△100） |
| **データ要件** | ConsolidatedLineItem が期間（period）で検索可能であること。前期のcomponentsと当期のcomponentsの差分計算が可能であること |

#### UX-5: 承認ステータスの一覧

| 項目 | 内容 |
|---|---|
| **場面** | マネージャーが「どの仕訳がまだ未承認か」を把握する |
| **期待される挙動** | 全仕訳のステータス（DRAFT/PENDING/APPROVED/REJECTED）が一覧表示され、フィルタ・ソート可能。未承認の仕訳をクリックするとUX-2の根拠表示に遷移する |
| **データ要件** | JournalEntry.status とワークフロー情報 |

### 4-2. UIは「薄く」、データ層が「厚い」

上記5つのUX要件は、**すべてデータモデルのクエリだけで実現できる**設計になっている。

UIの実装としては：
- 連結精算表をテーブル表示し、セルクリックで components を展開するだけ
- 仕訳一覧画面で calculation_trace をJSON→人間可読テキストにレンダリングするだけ
- リネージテーブルをBFS/DFSで辿り、影響範囲をハイライトするだけ

UIに凝る必要はないが、**データモデルの設計を間違えると後から辿れなくなる**。UIは後から変えられるが、データ構造は後から変えるのが極めて困難。

---

## 5. 実装上の注意点

### 5-1. リネージ記録の自動化

リネージの記録を開発者の「善意」に依存するとすぐ破綻する。

**方針: パイプラインのフレームワークレベルで強制する**

```
# 悪い例：開発者が手動でリネージを記録
result = calculate_unrealized_profit(inventory_data, margin_rate)
# リネージ記録を忘れる → 辿れなくなる

# 良い例：フレームワークがリネージを自動記録
@traced(task_id="4-3-5")
def calculate_unrealized_profit(
    inventory: TracedValue,    # TracedValueはvalue + source_refを内包
    margin: TracedValue
) -> TracedValue:
    return inventory.value * margin.value
    # フレームワークが自動的に:
    #   - input_data_refsを記録
    #   - calculation_traceを生成
    #   - 戻り値にリネージ情報を付与
```

すべての計算関数が `TracedValue` を入出力とするよう型レベルで強制することで、リネージ記録漏れをコンパイル時（型チェック時）に検出できる。

### 5-2. パフォーマンスへの配慮

リネージデータは膨大になりうる（子会社50社 × 勘定科目500 × 連結修正仕訳200 → 数十万のエッジ）。

| 対策 | 内容 |
|---|---|
| リネージの遅延解決 | 初回はIDのみ記録し、UIで辿るときに初めてJOINする |
| マテリアライズドビュー | よく使う辿りパターン（連結残高→個社内訳）は事前集計 |
| 辿りの深さ制限 | UIのデフォルトは2階層まで。「さらに辿る」ボタンで深くする |

### 5-3. データ保存先の選定

| 候補 | 適合する用途 |
|---|---|
| PostgreSQL | エンティティ本体 + リネージテーブル。JSONBカラムでcalculation_trace等を格納 |
| S3/MinIO | 元ファイル（Excelパッケージ等）のアーカイブ。file_hashで紐付け |
| SQLite | 開発初期のプロトタイプ。単一ファイルで完結 |

### 5-4. LLM生成物のトレーサビリティ

LLMが関与したデータポイント（質問票の文面、注記ドラフト、スキーマ推論結果等）は、追加で以下を記録する。

```
LLMTrace {
  id:              UUID
  data_point_id:   UUID       // 生成されたデータポイントのID
  model:           String     // 使用モデル（例："claude-sonnet-4-20250514"）
  prompt_hash:     String     // プロンプトのハッシュ（全文は別途保存）
  prompt_ref:      URI        // プロンプト全文の保存先
  response_ref:    URI        // レスポンス全文の保存先
  temperature:     Float
  confidence:      Float?     // LLMの自己評価信頼度（あれば）
  human_override:  Boolean    // 人間が修正したかどうか
  override_diff:   JSON?      // 修正があった場合の差分
}
```

**設計意図**: 監査法人から「このLLMが生成した注記は信頼できるのか」と問われた場合に、プロンプト・レスポンス・人間修正の有無を全て開示できる。

---

## 6. まとめ：データ設計のチェックリスト

MVP段階で最低限実装すべきデータ設計要件。

| # | 要件 | 理由 |
|---|---|---|
| 1 | 全数値にUUIDを付与する | 辿りの起点となるため。後からIDを振るのは困難 |
| 2 | SourceCellは生データを改変せず保持する | 原本性の担保。監査対応の基本 |
| 3 | NormalizedDataはSourceCellへの参照を必ず持つ | 入口のリネージが切れると全体が辿れなくなる |
| 4 | JournalEntryはinput_data_refsを必ず持つ | HITL承認の判断材料。ここが空だと承認できない |
| 5 | JournalEntryにcalculation_traceを記録する | 計算ロジックの透明性担保 |
| 6 | ConsolidatedLineItemはcomponentsで分解可能にする | ドリルダウンの基盤 |
| 7 | 全エンティティにバージョンを持たせる | 修正履歴の追跡。イベントソーシング的な運用 |
| 8 | リネージテーブル（lineage_edges）を用意する | 多段辿りと順方向インパクト分析の基盤 |
| 9 | LLM生成物にはLLMTraceを付与する | 監査対応・品質管理 |
| 10 | リネージ記録をフレームワークレベルで強制する | 記録漏れの防止。人間の善意に依存しない |
