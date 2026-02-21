# Design Docs Index

この `design/` ディレクトリは、本プロジェクトの仕様・設計・テスト方針の一次情報です。
実装・レビュー・自動生成（Codex含む）は、必ず本ディレクトリを参照してください。

**仕様変更時は `design/requirements_catalog.md` と `design/traceability.md` の更新を必須とする。**

**生成順序の正本は `README_codex_styleguide.md` とし、`design/index.md` は参照順序のみ定義する。**

---

# 🏗 生成順序（参照のみ）

生成順序は `README_codex_styleguide.md` の Step 0..10 を唯一の正本とする。

**例外ルール：人手入力は `architecture.md` の「0. 人手入力領域」のみ先行可とし、他章は所定の生成順序に従う。**

---
生成順序（要約）は以下の通り：

`PRD -> requirements_catalog -> context -> user_scenario -> screen_flow -> function -> function_detail(DRAFT) -> datamodel -> API -> test_case -> architecture -> function_detail(FINAL)`


# 📚 参照順序（必読ルート）

1. `agent.md`
2. `design/context.md`
3. `design/user_scenario.md`
4. `design/screen_flow.md`
5. `design/PRD.md`
6. `design/requirements_catalog.md`
7. `design/test_case.md`
8. `design/architecture.md`
9. `design/datamodel.md`
10. `design/api.md`
11. `design/function.md`
12. `design/function_detail.md`
13. `design/adr/`
14. `design/examples/`
15. `design/dev_rules.md`
16. `design/traceability.md`
17. `design/tasks.md`

---

# 📖 Document Specifications（ファイル別定義）

---

## context.md

### ■ 役割

* システム全体像の圧縮版
* 不変条件の明文化
* 主要フローと主要データの俯瞰
* Codexが最初に読む前提ドキュメント

### ■ 記述形式ルール

```
# System Context

## 1. 概要（5〜10行）

## 2. 不変条件（Invariants）
- 最大10項目

## 3. 主要フロー（最大3本）
### Flow-01: タイトル
1.
2.
3.

## 4. 主要データ
| Entity | 役割 | 一意キー |

## 5. 外部依存
-
```

禁止：実装詳細 / API形式 / 技術選定理由

---

## user_scenario.md

### ■ 役割

* ユーザー視点の動作ストーリー
* 正常系・例外系の業務フロー明示
* SCN-IDによる管理

### ■ 記述形式ルール

```
# User Scenarios

## SCN-001: タイトル

### 概要
1〜3行

### 登場ロール
-

### 前提条件
-

### 関連ID（必須: REQ-IDを1つ以上）
- REQ-

### 正常系
1.
2.
3.

### 例外系
- 条件:
  - 期待結果:

### 関連ドキュメント
-
```

禁止：DB定義 / APIレスポンス / 実装ロジック

---

## screen_flow.md

### ■ 役割

* 画面構成・遷移・UI責務の定義
* SCR-IDによる画面単位のトレーサビリティ確保
* `function.md` から画面仕様を分離
* UI責務（表示/操作/遷移/エラー表示）は `screen_flow.md` のみに記載する

### ■ 記述形式ルール

```
# Screen Flow

## SCR-001: 画面名

### 主目的
-

### 関連ID（必須: SCN-IDを1つ以上）
- SCN-

### 表示データ
-

### ユーザー操作
-

### バリデーション
-

### 遷移先
-

### エラー表示
-

### 対応FNC
-

### 対応SCN
-
```

禁止：API詳細 / 実装ロジック

---

## PRD.md

### ■ 役割

* 要件の一次情報
* 背景・目的・非目的の明示
* 受入条件の記述

### ■ 記述形式ルール

```
# PRD

## 1. 背景

## 2. 目的

## 3. 非目的

## 4. ユーザーストーリー
- As a ...
- I want ...
- So that ...

## 5. 要件一覧

## 6. 受入条件
Given:
When:
Then:

## 7. 用語
```

許容：雑多な記述・思考メモ
禁止：API確定形式 / DB構造定義


## requirements_catalog.md

### ■ 役割

* `PRD.md` から抽出した要件ID管理の正本
* 1行1要件での差分追跡
* `traceability.md` の `REQ-ID` 参照元

### ■ 記述形式ルール

```
# Requirements Catalog

## 運用ルール
- 1行1要件で管理する
- 形式: REQ-ID | 要件要約 | source_heading | source_excerpt | source_lines(optional)
- REQ-ID は Step 1（context生成前後）で AI が採番する
- source_lines（行番号）は編集で変動するため補助情報として扱う
- 同一要件判定は source_heading + source_excerpt を最優先する
- requirements_catalog 更新時の既存 REQ-ID 再利用条件は「source_heading 一致かつ source_excerpt 一致率 0.8 以上」とする（未満または意味変化時は新規採番）
- 主キーは REQ-ID と source_excerpt（source_lines は補助情報）

## 要件一覧
REQ-001 | ...
```

禁止：実装詳細の記載 / source_excerpt と一致しない要約

---

## test_case.md

### ■ 役割

* 判定可能な受入仕様
* SCNとの対応
* テスト種別の明示

### ■ 記述形式ルール

```
# Test Cases

## テスト方針
- unit
- integration
- e2e

## TC-001: タイトル（対応SCN明記）

### 関連ID（必須: SCN-ID または REQ-IDを1つ以上）
- SCN-

### 対応SCR
-

### 種別
-

### 前提
-

### Given
-

### When
-

### Then
-

### 後処理
-
```

ルール：曖昧語禁止

---

## architecture.md

### ■ 役割

* コンポーネント境界定義
* レイヤ責務分離
* 非機能要件の明示

### ■ 記述形式ルール

```
# Architecture

## 0. 人手入力領域（先に記載）
> 注: 自由記述・粗くて良い・詳細禁止

- システム概要（自由記述）
- 制約・前提（自由記述）
- 特記事項（自由記述）

## 1. 構成概要

## 2. レイヤ定義
### Layer名
責務:
依存:

## 3. データフロー

## 4. 非機能要件
- 性能
- 可用性
- 監視
```

禁止：メソッド詳細 / APIレスポンス定義

---

## datamodel.md

### ■ 役割

* データ構造の正
* 制約・インデックス定義
* ライフサイクル管理

### ■ 記述形式ルール

```
# Data Model

## Entity: 名前

### 説明

### 関連ID（必須: FNC-ID または API-IDを1つ以上）
- FNC-

### Fields
| name | type | null | unique | 説明 |

### 制約
- FK
- Index

### ライフサイクル
-
```

禁止：業務フロー / API定義

---

## api.md

### ■ 役割

* 外部契約の固定
* 認証・エラー・冪等性方針の明示
* API識別子の一意管理（`API-001` 形式）

### ■ 識別子ルール

- APIは `API-001` 形式の `API-ID` を必須とする。
- `METHOD /path` は識別子ではなくエンドポイント表現として併記する。
- トレーサビリティでは `API-ID` をキーとして参照する。

### ■ 記述形式ルール

```
# API Specification

## 共通仕様
- 認証
- エラー形式
- バージョニング

## METHOD /path

### API-ID（必須）
- API-001

### 説明

### エンドポイント
- METHOD /path

### Request
(json)

### Response
(json)

### Error
| Code | Meaning |

### 冪等性
-
```

禁止：内部アルゴリズム / DB内部構造説明

---

## function.md

### ■ 役割

* 機能一覧の整理
* 公開インターフェース責務明示

### ■ 記述形式ルール

```
# Functions

## FNC-001: 名前

### 責務
-

### 入力
-

### 出力
-

### 関連ID（必須: SCR-ID または SCN-IDを1つ以上）
- SCR-

### 関連SCN
-
```

禁止：画面遷移 / UI状態 / 表示文言

---

## function_detail.md

### ■ 役割

* 関数仕様の二段階運用（DRAFT → FINAL）
* DRAFTで概念を固定し、FINALで実装詳細を確定

### ■ 記述形式ルール

* 見出しは `## FNC-xxx methodName() [DRAFT]` または `## FNC-xxx methodName() [FINAL]` とする。
* DRAFT必須項目：`目的 / 入力概念 / 出力概念 / 永続化 / 副作用 / 想定例外 / TBD`
* FINALでのみ必須：`引数型 / 必須/任意 / 例外コード / 状態遷移 / 副作用確定`

```
# Function Detail

## FNC-001 methodName() [DRAFT]

### 目的
-

### 入力概念
-

### 出力概念
-

### 永続化
-

### 副作用
-

### 想定例外
-

### TBD
-

## FNC-001 methodName() [FINAL]

### 引数
| name | type | required | 説明 |

### 返却
-

### 例外コード
| code | 条件 | 説明 |

### 状態遷移
-

### 副作用確定
-
```

---

## adr/

### ■ 役割

* 設計判断の記録
* 横断的思想管理

### ■ 記述形式ルール

```
# ADR-0001-<scope>-<topic>

## 背景

## 選択肢

## 決定

## 理由

## 影響範囲

## 再検討条件
```

---

## examples/

### ■ 役割

* APIサンプル
* 境界値例
* 代表シナリオ

### ■ 記述形式ルール

* 実例のみ記載
* 解説は最小限
* 仕様と矛盾しないこと

---

## dev_rules.md

### ■ 役割

* 開発規約の明文化
* PR・テスト方針の統一

### ■ 記述形式ルール

```
# Development Rules

## 命名規則

## ディレクトリ構成

## テスト方針

## PRルール

## 禁止事項
```

---

# 🤖 Codex向け作業原則

* 推測で仕様を補完しない
* 不明点はTODOまたは質問で止める
* 変更前に影響範囲を列挙する
* ADRに反する変更は禁止
* test_case.mdを満たすことを完了条件とする
* `architecture.md` の「0. 人手入力領域」が未記入のときは、後続ファイル生成を保留する

---

この `design/` 配下のドキュメント群が
「仕様」「思想」「動作イメージ」「検証方法」を一貫して保証する。

---

## 順序逸脱時の扱い

* 所定順序から逸脱する生成要求は**生成停止**し、**要レビュー**として記録する。


---

## ✅ レビュー手順（トレーサビリティ）

- 変更レビュー時は `design/dev_rules.md` の「仕様変更PRチェックリスト」に従って確認する。
- 変更レビュー時は `design/traceability.md` を確認し、追加・変更されたIDが相互にリンクしていることを確認する。
- **孤立ID（どこにもリンクしないID）は不合格** とする。

---

## tasks.md

### ■ 役割

* 開発タスクの進捗管理の正本
* Sprint単位でのタスク分割と状況可視化
* 開発実施ごとの更新履歴の明確化

### ■ 記述形式ルール

```
# Task Management

## Sprint N

### Sprint Goal
-

## TASK-001: TaskName
- 状況: 未着手 | 実装中 | 実装済
- 実装内容:
  -
- 実装結果:
  -
- 残タスク:
  -
```

禁止：Sprintに紐づかないタスク管理 / 状況未更新の放置
