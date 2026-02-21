# Function Detail

## 記述ルール（2段階運用）

- 見出しは `## FNC-xxx methodName() [DRAFT]` または `## FNC-xxx methodName() [FINAL]` とする。
- `[DRAFT]` は概念整理用。詳細実装の確定値は書かない。
- `[FINAL]` は実装確定用。`[DRAFT]` のTBDをすべて解消する。

## DRAFT テンプレート（必須）

```md
## FNC-001 methodName() [DRAFT]

### 目的
-

### 関連ID（必須: SCR-ID または SCN-IDを1つ以上）
- SCR-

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
```

## FINAL テンプレート（FINALでのみ必須）

```md
## FNC-001 methodName() [FINAL]

### 関連ID（必須: SCR-ID または SCN-IDを1つ以上）
- SCR-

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

### 処理フロー
1.
2.
```
