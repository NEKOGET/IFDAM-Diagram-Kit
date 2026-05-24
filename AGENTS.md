# IFDAM Diagram Agent Rules

このディレクトリでIFDAM図を作成・修正するときは、以下を守る。

## 作図ルール

- 画面は `rectangle` で表現する。
- 画面には `VIEW`、`INPUT`、`ACTION` を必ず入れる。
- 操作は `cloud` で表現する。
- 処理は `usecase` で表現する。
- 接続は `画面 -> 操作 -> 処理 -> 次画面` の順にする。
- `画面 -> 画面` の直接接続は禁止する。
- `画面 -> 処理` の直接接続は禁止する。
- `操作 -> 画面` の直接接続は禁止する。
- 画面内のACTIONに書いた操作は、原則として図中の `cloud` にも起こす。
- 処理がない場合は、処理ノードに `処理なし` と書く。

## 分割ルール

- 図が大きくなりすぎる場合は、利用者の目的単位で分割する。
- 1枚に含める画面は3〜5個を目安にする。
- 一覧・作成・編集・削除は、必要に応じて別図に分ける。
- 未ログインとログイン中で表示・入力・操作が違う場合は、別画面として扱う。
- 処理が大きすぎる場合は、セッション確認、入力検証、データ保存、画面表示などに分ける。

## 成果物

- まず `.puml` を作る。
- PlantUMLで `.svg` を生成する。
- `plantuml -checkonly` を実行する。
- 既存の `.svg` がある場合は、`.puml` 更新後に再生成する。

## 参照

- 詳細な記法: `skills/ifdam-diagram/references/notation.md`
- 分割方針: `skills/ifdam-diagram/references/split-policy.md`
- PlantUML表現: `skills/ifdam-diagram/references/plantuml.md`
- レビュー観点: `skills/ifdam-diagram/references/review-checklist.md`
