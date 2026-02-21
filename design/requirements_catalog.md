# Requirements Catalog

`design/PRD.md` は人間が自然文で記述し、要件ID管理は本ファイルで行う。

## 運用ルール
- 1行1要件で管理する。
- 各要件は `REQ-ID | 要件要約 | source_heading | source_excerpt | source_lines(optional)` 形式で記載する。
- `REQ-ID` は AI が Step 1（context生成前後）で採番する（例: `REQ-001`）。
- `source_lines`（行番号）は編集で変動するため補助情報であり、主キーは `REQ-ID` と `source_excerpt` とする。
- 同一要件判定は `source_heading + source_excerpt` を最優先する。
- 既存 `REQ-ID` の再利用条件は「`source_heading` 一致かつ `source_excerpt` 一致率 0.8 以上」とする。
- 一致率が 0.8 未満、または要件の意味（主体・条件・達成結果）が変化した場合は新規 `REQ-ID` を採番する。

## 要件一覧

`REQ-ID | 要件要約 | source_heading | source_excerpt | source_lines(optional)`

`REQ-001 | 例: 初回登録ユーザーはメール認証を完了できること | 5. 要件一覧 | 初回登録時に確認メールを送信し、リンク検証後に本登録を完了する。 | PRD.md:L20-L21`
