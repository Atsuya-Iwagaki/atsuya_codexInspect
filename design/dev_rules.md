# Development Rules

## 命名規則

### ドキュメント名規約（大文字小文字）

- ドキュメントファイル名は `snake_case` の小文字で統一する。
- 例: `design/api.md`（`design/API.md` は使用しない）。
- 参照リンクや本文中の表記も実ファイル名に一致させる。

### ID命名規約

- APIの識別子は `API-001` 形式（`API-` + 3桁以上の連番）で統一する。
- `METHOD /path` はIDとして扱わず、API仕様上のエンドポイント表記として扱う。
- `design/traceability.md` には `API-ID` と `Endpoint(METHOD /path)` を分離して記載する。


## 要件同一性判定ルール

- `source_lines`（行番号）は編集で変動するため補助情報として扱い、同一性の主判定には使用しない。
- 同一要件の判定は `source_heading + source_excerpt` の一致を最優先とする。
- `design/requirements_catalog.md` 更新時の `REQ-ID` 再利用条件を以下とする。
  - `source_heading` が一致し、`source_excerpt` の一致率が 0.8 以上の場合は既存 `REQ-ID` を再利用する。
  - 一致率が 0.8 未満、または要件の意味（主体・条件・達成結果）が変化した場合は新規 `REQ-ID` を採番する。

## ディレクトリ構成

## テスト方針

## PRルール

- 仕様変更を含むPRでは `design/traceability.md` を必ず更新する。
- レビュー時に孤立ID（どこにもリンクしないID）が存在する場合は不合格とする。

## 仕様変更PRチェックリスト

- 生成順序逸脱の有無
- traceability更新
- 孤立ID有無
- REQ-IDが孤立していないか
- source_excerptが空でないか
- DRAFT残存有無
- architecture 0章整合
- 責務越境チェック（レビュー観点: UI責務はscreen_flow、functionは非UI責務のみ）

## 禁止事項
