# README_codex_styleguide.md

> 本書は、設計ドキュメントの**生成フローの正本（Single Source of Truth）**とする。

## 🎯 目的

本ドキュメントは、Codexを用いた設計生成・更新の作業手順を定義する。
目的は以下：

* ドキュメント間の矛盾を最小化する
* 人のレビュー負荷を抑える
* 設計を段階的に収束させる
* 振る舞い起点でデータ・APIを確定させる

---

# 🧭 基本方針（1 → 2 → 3 モデル）

## 1️⃣ 人がPRDを記載（＋ architecture 0章のみ先行入力可 + dev_ruleの命名規則）

PRDは一次情報として人が記載する。併せて **architecture.md の「0. 人手入力領域」だけは同時に入力**する。

* PRDは雑多でよい
* 目的・非目的・要求・ルール・制約を含める
* 完璧さは求めない

### なぜ同時に書くのか

* 構成の前提（境界・外部依存・実行形態）が不明だと、Codexが後続成果物を誤った方向に最適化しやすい
* 「できる/できない」「どこで責務分離するか」を早めに固定でき、矛盾が減る

### architecture.md の0章に最低限書くべき Skeleton（この時点では詳細禁止）

* コンポーネント境界（例：UI / API / Worker / DB / External）
* 外部依存（サービス名・責務）
* データ保管場所（DB種別は抽象で可）
* 非機能の優先順位（例：整合性＞性能、監査必須 等）
* 禁止事項（例：同期呼び出し禁止、直DBアクセス禁止 等）

> この段階では「図の精緻化」「技術選定の理由」「詳細データフロー」まで踏み込まない。あくまで前提条件の固定が目的。

### dev_rule.md の命名規則に最低限書くべき内容
* 要素ごとのsnake_case/camelCase/UpperCamelCaseなどの規則

**例外ルール：人手入力は `architecture.md` の「0. 人手入力領域」のみ先行可とし、他章は所定の生成順序に従う。**

---

## 2️⃣ Codexが派生物を生成（段階生成）

⚠️ **全ファイルを一括生成しないこと。**
必ず上位から順に生成し、各段階で人レビューを挟む。

---

# 🏗 段階的生成プロセス（正本）

以下を唯一の生成順序として固定する：

`PRD -> requirements_catalog -> context -> user_scenario -> screen_flow -> function -> function_detail(DRAFT) -> datamodel -> API -> test_case -> architecture -> function_detail(FINAL)`

## Step 0: PRD.md 作成（人手）

* PRDを一次情報として記載
* architecture.md は0章のみ人手で先行入力可

▶ 人レビュー

* 目的・非目的・制約が最低限そろっているか

---

## Step 0.5: requirements_catalog.md 更新

* `design/PRD.md` から要件を1行1要件で抽出して `design/requirements_catalog.md` に反映
* 形式は `REQ-ID | 要件要約 | source_heading | source_excerpt | source_lines(optional)`
* `REQ-ID` は AI が Step 1（context生成前後）で採番（例: `REQ-001`）し、主キーは `REQ-ID` と `source_excerpt`

▶ 人レビュー

* PRD本文（自然文）と要件カタログの対応が取れているか
* 採番の重複・欠番がないか

---

## Step 1: context.md 生成

* PRDから全体像を抽出
* 不変条件を明文化
* 主要フローを整理

▶ 人レビュー

* 概念誤解がないか
* 用語揺れの修正

---

## Step 2: user_scenario.md 生成

* contextを基にSCNを構造化
* 正常系 / 例外系を明文化

▶ 人レビュー

* 業務観点で違和感がないか

---

## Step 3: screen_flow.md 生成

* user_scenario を基に画面構成・遷移・UI責務を整理
* SCR-ID付与
* UI責務（表示/操作/遷移/エラー表示）は screen_flow に集約

▶ 人レビュー

* 画面遷移の過不足確認
* シナリオとの対応確認

---

## Step 4: function.md 生成

* screen_flow と user_scenario を基にシステムが提供する機能単位を整理
* FNC-ID付与
* 各機能の責務を明確化
* 画面仕様は含めない（UI責務は screen_flow 側で管理）

▶ 人レビュー

* 機能の過不足確認
* 責務の粒度確認

---

## Step 5: function_detail.md（DRAFT）生成

⚠️ この段階では「詳細確定しない」。

見出しは `## FNC-xxx methodName() [DRAFT]` 形式とし、各関数について以下を必須とする：

* 目的
* 入力概念
* 出力概念
* 永続化
* 副作用
* 想定例外
* TBD

例：

```
## FNC-001 createContract() [DRAFT]
- 目的：契約を作成する
- 入力概念：Donor, Contract
- 出力概念：ContractId
- 永続化：Contractを保存
- 副作用：MonthlyImpactを生成予定
- 想定例外：重複契約
- TBD：フィールド定義
```

▶ 人レビュー

* 操作単位として自然か
* 不要機能が混入していないか

---

## Step 6: datamodel.md 生成

function_detail（DRAFT）を満たす最小構造を設計。

* 永続化対象のみ定義
* 不要フィールドを作らない
* 制約を明確化

▶ 人レビュー（重要）

* 一意性
* 正規化
* 将来変更耐性

---

## Step 7: api.md 生成

functionとdatamodelを基に外部契約を定義。

* Request/Response形式
* エラー体系
* 冪等性

▶ 人レビュー（重要）

* 破壊的変更がないか
* 過剰公開していないか

---

## Step 8: test_case.md 生成

確定したfunction/API/datamodelを基に：

* Given / When / Then を具体化
* 判定可能な期待値を明示

▶ 人レビュー

* 曖昧語排除
* 判定可能性確認

---

## Step 9: architecture.md 生成

確定済みの機能・データ・契約を配置（0章を除く）。

▶ 人レビュー

* 責務分離が妥当か

---

## Step 10: function_detail.md（FINAL確定）

ここで初めて詳細確定する。

見出しは `## FNC-xxx methodName() [FINAL]` 形式とし、以下をFINALでのみ必須とする：

* 引数型
* 必須/任意
* 例外コード
* 状態遷移
* 副作用確定

DRAFTタグを削除し、`[FINAL]`へ更新。

▶ 人レビュー

* datamodel/API/testと矛盾がないか

---

## （任意）Step 11: ADR候補抽出

* 設計判断が分岐した箇所を列挙
* ADR化提案
* 人が採択したもののみ正式ADR化

---

## 3️⃣ 人が最終レビュー → Codexが整合調停

Codexに以下を実施させる：

1. ドキュメント間の矛盾抽出
2. 影響範囲列挙
3. 修正案提示（複数案）

## 4️⃣ design/tasks.md を作成してタスク管理を開始

整合調停後、Codexは `design/tasks.md` を作成（既存時は更新）し、以後の開発タスク管理を同ファイルで行う。

- タスクはSprintごとに管理する。
- 各タスクは `##` 見出しに `TaskId` と `TaskName` を持たせる（例：`## TASK-001: 初期ログイン実装`）。
- 各タスクは以下の要素を必須とする。
  - 状況（`未着手` / `実装中` / `実装済`）
  - 実装内容
  - 実装結果
  - 残タスク

必要に応じてPRDも更新対象とする。

---

# ⚖ 矛盾防止原則

* 振る舞い（function）起点で構造を決める
* function_detailは二段階化（DRAFT → FINAL）
* Hard Spec（API / datamodel / test_case）は慎重に扱う
* 変更時は必ず影響範囲を列挙
* 下位生成後に上位を無断変更しない

---

# 🚫 禁止事項

* 全ファイル一括再生成
* 差分確認なしの全面書き換え
* PRDの目的・非目的の無断変更
* ADRに反する変更
* DRAFT状態を放置したまま確定扱いにすること

---

# ✅ 完了条件

* test_case.md を満たす
* ドキュメント間に矛盾がない
* `requirements_catalog.md` の `REQ-ID` と `traceability.md` の参照が整合している
* DRAFTがすべて解消されている
* ADRに反していない
* 人が設計意図を保持できていると判断する

---

# 🧠 なぜこの順序か

一括生成では：

* 概念の飛躍が起きやすい
* 用語揺れが増える
* データ構造が肥大化する

この段階生成では：

* 振る舞いから構造を決定
* 必要最小限のデータ設計
* API過剰設計を防止
* 最後に詳細を安全に確定

---

この手順に従うことで、Codexを「暴走する生成器」ではなく、
「段階的に収束する設計アシスタント」として運用する。

---

## 順序逸脱時の扱い

* 所定順序から逸脱する生成要求は**生成停止**し、**要レビュー**として記録する。
