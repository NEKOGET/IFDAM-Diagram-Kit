# IFDAM Diagram Kit

IFDAM は `Interface, Function and DataStore Application Model` の略です。

このキットでは、IFDAM図を「画面」「操作」「処理」「次画面」を整理するアプリケーション設計図として扱います。
PlantUMLで `.puml` を作成し、必要に応じて `.svg` を生成します。

## 基本ルール

IFDAM図は以下の順序で接続します。

```text
画面
  ↓
ACTION
  ↓
処理
  ↓
次の画面
```

図形の意味:

| 意味 | PlantUML |
| --- | --- |
| 画面 | `rectangle` |
| 操作 | `cloud` |
| 処理 | `usecase` |

画面には必ず以下を記載します。

```text
画面名

VIEW
・表示されるもの

INPUT
・入力できるもの

ACTION
・利用者が操作できるもの
```

## 分割方針

1枚の図が横にも縦にも長くなりすぎないように、利用者の目的単位で分割します。

目安:

- 画面: 3〜5個まで
- ACTION: 5〜8個まで
- 処理: 6〜10個まで
- 分岐: 2〜3本まで

分割例:

- 一覧 → 詳細
- 詳細 → ログイン → 入力
- 入力 → 確認
- 確認 → 決済 → 完了
- 一覧 → 新規作成
- 一覧 → 編集
- 一覧 → 削除確認 → 削除完了

詳しいルールは `references/` を参照してください。

## ファイル構成

```text
ifdam_diagram_kit/
  README.md
  AGENTS.md
  skills/
    ifdam-diagram/
      SKILL.md
      references/
        notation.md
        split-policy.md
        plantuml.md
        review-checklist.md
      examples/
        login-flow.puml
        login-flow.svg
```

## SVG生成

```bash
plantuml -tsvg path/to/diagram.puml
```

構文確認:

```bash
plantuml -checkonly path/to/diagram.puml
```

## Examples

このキットには、汎用的なログイン画面フローのサンプルを含めています。

プロジェクト固有の画面名や業務名を含むサンプルは、利用するプロジェクト側の `examples/` や設計資料に置いてください。

```text
skills/ifdam-diagram/examples/
  login-flow.puml
  login-flow.svg
```
