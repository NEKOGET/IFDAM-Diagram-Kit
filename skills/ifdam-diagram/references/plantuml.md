# PlantUML Conventions for IFDAM

## Shape Mapping

```plantuml
rectangle "Screen" as Screen
cloud "Operation" as Operation
usecase "Process" as Process
```

## Screen Template

```plantuml
rectangle "画面名\n--\nVIEW\n・表示項目\n--\nINPUT\n・入力項目\n--\nACTION\n・操作" as ScreenName
```

## Flow Template

```plantuml
@startuml
title Example IFDAM

left to right direction
skinparam shadowing false
skinparam defaultFontName "Hiragino Sans"

rectangle "画面A\n--\nVIEW\n・表示項目\n--\nINPUT\n・入力項目\n--\nACTION\n・次へ" as ScreenA
cloud "次へ\nをクリック" as NextClick
usecase "入力確認処理" as ValidateInput
rectangle "画面B\n--\nVIEW\n・確認内容" as ScreenB

ScreenA --> NextClick
NextClick --> ValidateInput
ValidateInput --> ScreenB

@enduml
```

## Commands

Render SVG:

```bash
plantuml -tsvg path/to/file.puml
```

Check syntax:

```bash
plantuml -checkonly path/to/file.puml
```
