# Traceability Matrix

仕様間の対応関係を横断管理するためのトレーサビリティ表。

## 運用ルール
- すべての ID は少なくとも 1 つの上流 ID（例: SCN は REQ、SCR は SCN、FNC は SCR または SCN）に紐づける。
- 新規 ID を追加・更新した場合は本表を同時更新する。
- `状態` は `草案` または `確定` を使用する。
- レビュー観点: `REQ-ID` が孤立していないか、`source_excerpt` が空でないかを確認する。

## 対応表

| REQ-ID | SCN-ID | SCR-ID | FNC-ID | API-ID | Endpoint(METHOD /path) | Entity | TC-ID | 状態(草案/確定) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | SCN-XXX | SCR-XXX | FNC-XXX | API-001 | `POST /v1/examples` | EntityName | TC-XXX | 草案 |
