# データ変異のトレーサビリティ設計

## 1. 問題の再定義

前回の設計では「A→B→C→Dとデータが流れる」という **静的なリネージ** を整理した。
しかし実務では：

- パッケージが修正再提出される（SourceCellの変更）
- 為替レートが確定前に暫定値→確定値に差し替わる（パラメータの変更）
- 内部取引の照合差異が解消されて消去額が変わる（NormalizedDataの変更）
- レビュー差戻しで仕訳が修正される（JournalEntryの変更）
- 監査法人の指摘で新たな仕訳が追加される（JournalEntryの追加）
- 連結範囲の見直しで子会社がまるごと除外される（大規模な削除）
- 上記すべてが「連結作業の途中で」「複数回」「予測不能なタイミングで」起きる

つまり必要なのは **「いつ・誰が・なぜ・何を・どう変えたか」を記録し、その変更がどこまで波及したか（または、まだ波及していないか）を追跡する仕組み** である。

---

## 2. 変異が起きる全パターンの洗い出し

### 2-1. 変異のトリガー分類

連結決算プロセスで発生するデータ変異を、トリガー別に網羅する。

| # | トリガー | 変異の内容 | 影響範囲 | 発生頻度 |
|---|---|---|---|---|
| M1 | パッケージの修正再提出 | SourceCellの値が変わる（全面差替えまたは一部修正） | SourceCell → NormalizedData → 関連JournalEntry → ConsolidatedLineItem → DisclosureItem（全層に波及） | 高（ほぼ毎期、複数社で発生） |
| M2 | パッケージの遅延提出 | 新しいSourceCellが追加される（未提出だった子会社分） | NormalizedData以降の全層に新規追加 | 中 |
| M3 | 為替レートの更新 | 暫定レート→確定レートへの差替え | NormalizedData（外貨建て全社分）→ 関連JournalEntry → 以降全層 | 高（期末日前後で確定） |
| M4 | 内部取引照合差異の解消 | NormalizedDataの内部取引データが修正される | 消去仕訳（4-2, 4-3系） → ConsolidatedLineItem → DisclosureItem | 高 |
| M5 | Q&A回答による修正 | SourceCellまたはNormalizedDataの修正 | M1と同様 | 高 |
| M6 | 会計方針調整仕訳の修正 | JournalEntry（3-2系）の修正 | ConsolidatedLineItem → DisclosureItem | 中 |
| M7 | レビュー差戻しによる仕訳修正 | JournalEntryのlines（金額・科目）の修正 | ConsolidatedLineItem → DisclosureItem | 中 |
| M8 | 監査法人指摘による仕訳追加/修正 | 新規JournalEntryの追加、または既存の修正 | ConsolidatedLineItem → DisclosureItem | 中（監査最終段階で集中） |
| M9 | 連結範囲の変動（期中取得/売却） | 子会社まるごとのデータ追加/除外、資本連結仕訳の追加 | 全層 | 低（ただし影響は広範） |
| M10 | パラメータ変更（税率、償却年数等） | JournalEntryの再計算 | 該当仕訳 → ConsolidatedLineItem → DisclosureItem | 低 |
| M11 | セグメント区分の変更 | セグメント配賦の再計算 | セグメント情報 → 注記 | 低 |
| M12 | 開示方針の変更（表示科目の組替え等） | DisclosureItemの再構成 | DisclosureItemのみ | 低 |
| M13 | 誤取込みの取消し | SourceCellの論理削除 | M1と同じ波及パターン | 低 |

### 2-2. 変異の性質による分類

| 分類 | 説明 | 該当するトリガー |
|---|---|---|
| **Upstream変異** | データの入口（SourceCell, パラメータ）が変わり、下流に波及する | M1, M2, M3, M5, M9, M10, M13 |
| **Midstream変異** | 中間データ（NormalizedData, JournalEntry）が直接変わる | M4, M6, M7, M8 |
| **Downstream変異** | 出口（DisclosureItem）のみ変わる。上流には影響しない | M11, M12 |

設計上最も難しいのは **Upstream変異** 。1つのSourceCellの変更が、リネージグラフ上で数十〜数百のノードに波及しうる。

---

## 3. データ変異管理の設計

### 3-1. 設計原則

| 原則 | 内容 |
|---|---|
| **Append-Only** | データは上書きしない。変更は常に「新バージョンの追加」で表現する。削除は論理削除（soft delete） |
| **因果の記録** | すべての変異は「なぜ変わったか」（トリガー）を記録する。理由のない変更は存在しない |
| **波及の明示** | 変更が下流に「影響しうる」範囲を自動検出し、「まだ再計算されていない」状態を可視化する |
| **原子的な変更セット** | 1つのトリガーに起因する複数のデータ変更を、1つのグループとしてまとめて記録する |

### 3-2. 追加エンティティ：ChangeEvent と ChangeSet

前回の5エンティティ（SourceCell, NormalizedData, JournalEntry, ConsolidatedLineItem, DisclosureItem）に加え、変異管理のための2つのエンティティを追加する。

---

#### ChangeSet（変更セット）

「1つの業務上の理由」に紐づく変更のまとまり。

```
ChangeSet {
  id:             UUID
  trigger_type:   Enum          // PACKAGE_RESUBMIT / RATE_UPDATE / QA_RESPONSE /
                                // REVIEW_FEEDBACK / AUDIT_ADJUSTMENT /
                                // SCOPE_CHANGE / PARAMETER_UPDATE /
                                // ERROR_CORRECTION / SEGMENT_CHANGE /
                                // DISCLOSURE_CHANGE
  trigger_detail: String        // 人間が読める説明
                                // 例："B社から修正パッケージ再提出（売掛金の計上漏れ修正）"
  triggered_by:   ActorRef      // 誰がトリガーしたか（人間 or エージェント）
  created_at:     Timestamp
  status:         Enum          // IN_PROGRESS / COMPLETED / ROLLED_BACK
  
  // このChangeSetに含まれる個別変更のリスト
  events:         List<ChangeEvent>
  
  // 影響範囲のサマリー（後述の陳腐化伝播で算出）
  affected_entity_count:  Int      // 影響を受けたエンティティ数
  recalc_status:          Enum     // PENDING / PARTIAL / COMPLETE
}
```

**設計意図**:
- 「B社のパッケージ再提出」という1つの業務イベントで、SourceCell 50件の更新 + NormalizedData 50件の再計算 + JournalEntry 5件の再計算 … が発生する。これを1つの ChangeSet としてグループ化する
- レビュアーが「直近の変更セット一覧」を見て、何が起きたかを把握できる
- ロールバックが必要な場合、ChangeSet単位で戻せる

---

#### ChangeEvent（個別変更イベント）

1つのデータポイントに対する1回の変更。

```
ChangeEvent {
  id:              UUID
  changeset_id:    UUID          // 所属するChangeSet
  
  // 何が変わったか
  entity_type:     Enum          // SOURCE_CELL / NORMALIZED_DATA / JOURNAL_ENTRY /
                                 // CONSOLIDATED_LINE / DISCLOSURE_ITEM / PARAMETER
  entity_id:       UUID          // 変更対象のエンティティID
  operation:       Enum          // CREATE / UPDATE / SOFT_DELETE / RESTORE
  
  // 変更の詳細
  field_changes:   List<FieldChange>   // フィールド単位の差分
  
  // バージョン管理
  version_before:  Int?          // 変更前バージョン（CREATEの場合はnull）
  version_after:   Int           // 変更後バージョン
  
  // メタデータ
  timestamp:       Timestamp
  actor:           ActorRef      // 変更実行者
}
```

```
FieldChange {
  field_name:     String         // 変更されたフィールド名（例："parsed_value", "amount"）
  old_value:      String?        // 変更前の値（文字列表現）
  new_value:      String?        // 変更後の値
  change_type:    Enum           // VALUE_CHANGE / ADDITION / REMOVAL
}
```

**設計意図**:
- フィールド単位の差分を記録することで、「何が」「どう」変わったかをピンポイントで把握できる
- `old_value` / `new_value` を文字列で保持するのは、型の異なるフィールド（数値、文字列、日付等）を統一的に扱うため
- 1つのChangeEventは1つのエンティティの1回の変更を表す。複数エンティティにまたがる変更はChangeSet内の複数のChangeEventとして記録される

---

### 3-3. 既存エンティティへの変更

前回設計した5エンティティに、変異管理のためのフィールドを追加する。

```
// 全エンティティ共通で追加するフィールド群（Mixin的に適用）
MutationTracking {
  version:           Int           // 現在のバージョン番号
  is_active:         Boolean       // 論理削除フラグ（falseなら削除済み）
  created_by_event:  UUID          // このバージョンを生成したChangeEvent.id
  supersedes:        UUID?         // 前バージョンのエンティティID（初版はnull）
  
  // 陳腐化管理（後述）
  is_stale:          Boolean       // 上流の変更により再計算が必要か
  stale_since:       Timestamp?    // 陳腐化した時刻
  stale_reason:      UUID?         // 陳腐化の原因となったChangeSet.id
}
```

**全エンティティのライフサイクル**

```
[生成] ──→ [Active, v1] ──→ [修正] ──→ [Active, v2] ──→ [修正] ──→ [Active, v3]
                                                                         │
                                                              [論理削除] ──→ [Inactive, v3]
                                                                         │
                                                              [復元]     ──→ [Active, v4]

各遷移にChangeEventが1つ対応する。
過去バージョンはすべて保持される（v1, v2は supersedes チェーンで辿れる）。
```

---

## 4. 陳腐化伝播（Staleness Propagation）

### 4-1. 問題

SourceCellが変更されたとき、下流のNormalizedData → JournalEntry → ConsolidatedLineItem → DisclosureItem は「古いデータに基づいて計算された状態」になる。これを **陳腐化（stale）** と呼ぶ。

陳腐化した状態で連結FSをレビューしても意味がないため、「どこが最新で、どこが古いか」を可視化する必要がある。

### 4-2. 伝播ロジック

```
1. SourceCell が変更される
     ↓
2. lineage_edges を順方向に辿り、直接の子ノード（NormalizedData）を特定
     ↓
3. 子ノードに is_stale = true, stale_reason = ChangeSet.id をセット
     ↓
4. 子ノードからさらに順方向に辿り、孫ノード（JournalEntry）に同様にセット
     ↓
5. 以下、リーフノード（DisclosureItem）まで再帰的に伝播
```

**実装上のポイント**:

| 論点 | 方針 |
|---|---|
| 伝播のタイミング | ChangeEventの記録と同期的に実行（非同期にすると「まだstaleがセットされていない」状態でレビューしてしまうリスク） |
| 伝播の範囲 | lineage_edgesのDAGを幅優先探索（BFS）で辿る |
| パフォーマンス | 子会社1社のパッケージ修正で影響するノードは通常数百〜数千。BFSの計算量としては十分軽量 |
| 二重伝播の回避 | すでに `is_stale = true` のノードに到達したら、その先の伝播はスキップ（すでにstaleなら子孫もstale） |

### 4-3. 陳腐化の解消

陳腐化は「再計算」によって解消される。

```
1. NormalizedData を再計算（SourceCell v2 のデータでマッピング＋換算を再実行）
     → NormalizedData v2 を生成、is_stale = false に
     ↓
2. このNormalizedDataを入力として使っている JournalEntry を再計算
     → JournalEntry v2 を生成、is_stale = false に
     ↓
3. ConsolidatedLineItem を再集計
     → is_stale = false に
     ↓
4. DisclosureItem を再生成
     → is_stale = false に
```

**再計算の粒度**: 陳腐化した最上流のノードから順に再計算する。途中のノードが人間の判断を必要とする場合（例：Level 3のタスクに紐づくJournalEntry）は、そのノードで再計算が止まりHITLキューに入る。

```
再計算の流れ:

  [stale] NormalizedData ──自動再計算──→ [fresh]
      ↓
  [stale] JournalEntry（ルールベース）──自動再計算──→ [fresh]
      ↓
  [stale] JournalEntry（HITL必要）──★ 人間の承認待ち ★──→ [pending]
      ↓（承認後）
  [stale] ConsolidatedLineItem ──自動再集計──→ [fresh]
      ↓
  [stale] DisclosureItem ──自動再生成──→ [fresh]
```

### 4-4. 陳腐化の状態遷移

各エンティティの鮮度を3状態で管理する。

```
FRESH（最新）
  ├── 上流変更あり → STALE（陳腐化）
  │                    ├── 自動再計算完了 → FRESH
  │                    ├── HITL承認待ち   → PENDING_RECALC
  │                    │                     ├── 承認    → FRESH
  │                    │                     └── 差戻し  → STALE（修正後に再度再計算）
  │                    └── 手動で「変更なし」確認 → FRESH（値は変わらないが確認済み）
  └── 削除 → INACTIVE
```

---

## 5. ポイントインタイム・クエリ（任意時点の復元）

### 5-1. なぜ必要か

- 「先週金曜の時点の連結BSはどうだったか」（監査法人から提出を求められた中間データ）
- 「パッケージ再提出の前後で連結PLがどう変わったか」（変更影響の確認）
- 「第1回レビューの時点と最終確定の時点の差分」（レビュープロセスの記録）

### 5-2. 実現方法

#### 方式A: バージョン＋タイムスタンプで復元

全エンティティの全バージョンを保持しているため、「指定した時点で active だった最新バージョン」を条件検索で取得できる。

```sql
-- 2026-04-01 時点のNormalizedDataを取得する擬似SQL
SELECT * FROM normalized_data nd
WHERE nd.company_id = 'subsidiary_A'
  AND nd.is_active = true
  AND nd.created_at <= '2026-04-01T23:59:59'
  AND nd.version = (
    SELECT MAX(version) FROM normalized_data
    WHERE entity_id = nd.entity_id
      AND created_at <= '2026-04-01T23:59:59'
  )
```

#### 方式B: スナップショット

主要なマイルストーン（パッケージ確定時、第1回レビュー完了時、監査法人提出時、最終確定時等）で連結精算表全体のスナップショットを保存する。

```
Snapshot {
  id:              UUID
  milestone:       String      // 例："第1回レビュー完了"
  created_at:      Timestamp
  created_by:      ActorRef
  
  // 全ConsolidatedLineItemの値をJSONで丸ごと保存
  consolidated_data:  JSON
  
  // 全DisclosureItemの値
  disclosure_data:    JSON
  
  // この時点でのChangeSetの最新ID（ここまでの変更が反映済み）
  last_changeset_id:  UUID
}
```

**推奨: 両方を併用**
- 方式Aは任意の時点を復元でき柔軟性が高い。ただし復元クエリが複雑でパフォーマンスに注意
- 方式Bは特定のマイルストーンを高速に復元できる。監査法人対応に有用
- 通常のドリルダウンやレビューは方式Aの「最新版」クエリで十分。マイルストーン間の比較は方式Bを使用

---

## 6. 変更差分の可視化

### 6-1. ChangeSet単位の差分サマリー

レビュアーが「最近の変更」を概観するためのビュー。

```
ChangeSetSummary {
  changeset_id:      UUID
  trigger_type:      "PACKAGE_RESUBMIT"
  trigger_detail:    "B社パッケージ再提出（売掛金計上漏れ修正）"
  triggered_by:      "田中太郎"
  timestamp:         "2026-04-05 14:30"
  
  // 影響サマリー
  source_cells_changed:       12
  normalized_data_changed:     8
  journal_entries_affected:    3
  consolidated_lines_affected: 15
  disclosure_items_affected:   5
  
  // 金額インパクト（主要科目の変動）
  material_impacts: [
    { account: "売掛金",     before: 4800, after: 5000, diff: +200 },
    { account: "売上高",     before: 9500, after: 9700, diff: +200 },
    { account: "売上原価",   before: 7100, after: 7250, diff: +150 },
    { account: "当期純利益", before: 1200, after: 1235, diff: +35  }
  ]
  
  // 再計算ステータス
  recalc_complete:     true
  hitl_pending_count:  0
}
```

### 6-2. エンティティ単位の変更履歴

特定のデータポイント（例：連結BSの売掛金）の変遷を時系列で表示。

```
EntityHistory for ConsolidatedLineItem (account: "売掛金") {
  timeline: [
    {
      version: 1,
      timestamp: "2026-03-25 10:00",
      changeset: "初回パッケージ取込み",
      amount: 4500,
      components_summary: "A社2000 + B社1500 + C社1200 − 消去△200"
    },
    {
      version: 2,
      timestamp: "2026-03-28 16:00",
      changeset: "C社パッケージ修正再提出",
      amount: 4600,
      diff_from_prev: +100,
      diff_detail: "C社 1200→1300 (+100)",
      components_summary: "A社2000 + B社1500 + C社1300 − 消去△200"
    },
    {
      version: 3,
      timestamp: "2026-04-02 09:00",
      changeset: "内部取引照合差異の解消",
      amount: 4550,
      diff_from_prev: -50,
      diff_detail: "消去額 △200→△250 (−50)",
      components_summary: "A社2000 + B社1500 + C社1300 − 消去△250"
    },
    {
      version: 4,
      timestamp: "2026-04-05 14:30",
      changeset: "B社パッケージ再提出",
      amount: 4750,
      diff_from_prev: +200,
      diff_detail: "B社 1500→1700 (+200)",
      components_summary: "A社2000 + B社1700 + C社1300 − 消去△250"
    }
  ]
}
```

---

## 7. 再計算の制御

### 7-1. 再計算戦略

上流が変更されたとき、下流をどう再計算するか。

| 戦略 | 概要 | 適用場面 |
|---|---|---|
| **即時カスケード** | 上流変更時に下流を自動で即座に再計算 | Level 4タスク（ルールベースで人間介入不要な計算）。例：外貨換算、単純消去 |
| **遅延カスケード** | 上流変更時にstaleフラグだけ立て、再計算は明示的にトリガー | Level 3タスク（人間確認が必要）。例：未実現利益消去、税効果 |
| **バッチ再計算** | 特定のタイミング（例：全パッケージ確定後）で一括再計算 | ConsolidatedLineItem, DisclosureItem |
| **手動再計算** | 人間が明示的に「再計算」ボタンを押す | Level 1-2タスク。例：注記ドラフト再生成 |

### 7-2. 再計算の依存関係管理

再計算は上流から順に行う必要がある（NormalizedDataが最新でないのにJournalEntryを再計算しても意味がない）。

```
再計算の依存グラフ（トポロジカルソートで実行順を決定）:

  SourceCell（変更の起点。再計算不要、新しいデータがそのまま入る）
      ↓
  NormalizedData（SourceCell＋マッピングルール＋為替レートから再計算）
      ↓
  JournalEntry（NormalizedData＋パラメータ＋ルールから再計算）
      ↓
  ConsolidatedLineItem（全NormalizedData＋全JournalEntryを再集計）
      ↓
  DisclosureItem（ConsolidatedLineItem＋表示ルールから再生成）
```

**実装パターン: Recalculation Queue**

```
RecalcTask {
  id:              UUID
  entity_type:     Enum
  entity_id:       UUID
  triggered_by:    UUID          // ChangeSet.id
  priority:        Int           // 依存の深さ（浅いほど優先）
  status:          Enum          // QUEUED / IN_PROGRESS / COMPLETED / BLOCKED_BY_HITL
  depends_on:      List<UUID>    // 先に完了すべきRecalcTask.id
}
```

再計算エンジンはこのキューを依存順に処理する。HITLが必要なタスクに到達したら `BLOCKED_BY_HITL` にしてキューに残し、人間が承認したら後続を再開する。

---

## 8. 削除の扱い

### 8-1. 論理削除の原則

連結決算のデータは監査証跡として保全義務があるため、物理削除は行わない。

```
// 論理削除
entity.is_active = false
entity.version += 1

// ChangeEventとして記録
ChangeEvent {
  operation: SOFT_DELETE,
  entity_id: ...,
  field_changes: [
    { field: "is_active", old: "true", new: "false" }
  ]
}
```

### 8-2. 削除の波及

エンティティが論理削除された場合、そのエンティティを参照している下流ノードも再計算が必要。

```
例：子会社Dが連結範囲から除外される場合

1. D社のSourceCell群 → is_active = false
2. D社のNormalizedData群 → is_active = false
3. D社のデータを入力として使っていたJournalEntry群
   → 再計算（D社分のデータがなくなるため金額が変わる）
   → D社のみに関連する仕訳（例：D社の資本連結）は is_active = false
4. ConsolidatedLineItem → 再集計（D社のcomponentが消える）
5. DisclosureItem → 再生成
```

### 8-3. 復元

誤って削除した場合、ChangeSetごとロールバックできる。

```
// ロールバック処理
1. ChangeSet.status = ROLLED_BACK に更新
2. ChangeSet内の全ChangeEventを逆順に処理
   - SOFT_DELETE → is_active = true に戻す（RESTORE）
   - UPDATE → old_valueに戻す
   - CREATE → is_active = false に
3. 影響範囲の陳腐化伝播を再実行
4. 再計算キューに投入
```

---

## 9. 全体データモデルの改訂図

前回の5エンティティ＋今回の変異管理を統合した全体像。

```
┌─────────────────────────────────────────────────────────────┐
│                    ChangeSet (変更セット)                     │
│  trigger_type, trigger_detail, triggered_by, status          │
│                                                              │
│  ┌──────────────────────────────────────────────────┐       │
│  │  ChangeEvent (個別変更)                           │       │
│  │  entity_type, entity_id, operation, field_changes │       │
│  │  version_before → version_after                   │       │
│  └──────────┬───────────────────────────────┬────────┘       │
│             │ 記録                          │ 記録           │
└─────────────┼───────────────────────────────┼────────────────┘
              ▼                               ▼
┌──────────────┐  lineage  ┌──────────────────┐  lineage  ┌──────────────┐
│  SourceCell  │──────────▶│ NormalizedData   │──────────▶│ JournalEntry │
│  (生データ)  │           │ (正規化データ)    │           │ (連結仕訳)   │
│              │           │                  │           │              │
│ + version    │           │ + version        │           │ + version    │
│ + is_active  │           │ + is_active      │           │ + is_active  │
│ + is_stale   │           │ + is_stale       │           │ + is_stale   │
│ + created_by │           │ + created_by     │           │ + created_by │
│   _event     │           │   _event         │           │   _event     │
└──────────────┘           └──────────────────┘           └──────┬───────┘
                                                                 │
                                              lineage            │ lineage
                                                ▼                ▼
                                  ┌──────────────────────────────────┐
                                  │     ConsolidatedLineItem         │
                                  │     (連結精算表の行)              │
                                  │                                  │
                                  │  + version / is_active / is_stale │
                                  └──────────────┬───────────────────┘
                                                 │ lineage
                                                 ▼
                                  ┌──────────────────────────────────┐
                                  │       DisclosureItem             │
                                  │     (開示資料の数値)              │
                                  │                                  │
                                  │  + version / is_active / is_stale │
                                  └──────────────────────────────────┘


横断:
  lineage_edges  ──  エンティティ間の参照関係（DAG）
  Snapshot       ──  マイルストーン時点の全体スナップショット
  RecalcTask     ──  再計算キュー
  LLMTrace       ──  LLM生成物のプロンプト/レスポンス記録
```

---

## 10. UIへの反映（前回のUX要件との統合）

前回定義した5つのUX要件に、変異管理の観点を追加する。

| UX要件 | 前回の定義 | 変異管理の追加要素 |
|---|---|---|
| UX-1 数値ドリルダウン | 連結残高→個社＋仕訳に分解 | 各componentのバージョンと鮮度（fresh/stale）を表示。staleなcomponentは視覚的に区別（例：背景色を薄くする、⚠アイコン） |
| UX-2 仕訳根拠表示 | calculation_traceの表示 | 入力データが変更されている場合「この入力は v2 に更新済み。仕訳は v1 のデータで計算されたまま（要再計算）」と表示 |
| UX-3 変更インパクト | 変更の波及範囲をハイライト | ChangeSetSummaryを表示。金額インパクト（主要科目の before/after/diff）を一覧化 |
| UX-4 前期比較 | 前期との増減分析 | 同一期内のバージョン間比較にも対応（「月曜の値 vs 金曜の値」） |
| UX-5 承認ステータス | 仕訳のステータス一覧 | staleな仕訳（再計算が必要だが未実施）を「要注意」として強調表示 |

### 追加UX

| UX要件 | 内容 |
|---|---|
| **UX-6 変更履歴タイムライン** | 任意のエンティティの全バージョン履歴を時系列表示。各バージョンの diff を表示。EntityHistory（§6-2）をそのままレンダリング |
| **UX-7 鮮度ダッシュボード** | 連結精算表全体のstale/fresh状況を俯瞰。「全1,200行中、fresh: 1,150、stale: 45、pending_recalc: 5」のような集計。staleが残っている状態ではレビュー完了にできないゲートとして機能 |
| **UX-8 再計算トリガー** | staleなエンティティを選択して「再計算」を実行するUI。自動再計算可能なもの（Level 4）は一括再計算ボタン。HITL必要なもの（Level 3）は承認キューに投入 |

---

## 11. 実装優先度

| 優先度 | 項目 | 理由 |
|---|---|---|
| **P0（MVP必須）** | 全エンティティの version / is_active / created_by_event | これがないと一切の変更追跡ができない |
| **P0** | ChangeSet / ChangeEvent の記録 | 変更の「なぜ」が辿れないと監査対応不可 |
| **P0** | lineage_edges（前回設計分） | ドリルダウンの基盤 |
| **P1（初期リリース）** | 陳腐化伝播（is_stale + BFS伝播） | staleな状態でレビューするリスクを防止 |
| **P1** | RecalcTask キュー | 再計算の順序制御 |
| **P1** | UX-7 鮮度ダッシュボード | レビュアーが「今安全にレビューできるか」を判断する基盤 |
| **P2（安定稼働後）** | Snapshot（マイルストーン保存） | 監査法人対応の効率化 |
| **P2** | ポイントインタイム・クエリ | 任意時点復元は高度な要件。P1まででも ChangeSet 単位の差分で運用可能 |
| **P2** | ロールバック機能 | 頻度は低いが、誤操作時のセーフティネット |
