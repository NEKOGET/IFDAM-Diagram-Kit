# IFDAM Notation

IFDAM means `Interface, Function and DataStore Application Model`.

An IFDAM diagram describes an application flow from screen to operation to processing to the next screen.

## Shapes

| Shape | Meaning |
| --- | --- |
| Rectangle | Screen |
| Cloud | Operation from ACTION, written as `処理する` in Japanese diagrams |
| Usecase / ellipse | Processing |

## Screen

A screen must contain:

```text
Screen name

VIEW
・Things displayed to the user

INPUT
・Things the user can enter or select

ACTION
・Operations the user can perform
```

If there is no input, write `なし`.

## Connection

Use this order:

```text
screen -> operation -> process -> next screen
```

Do not skip the action or process node.
If there is no processing step, add a process node labeled `処理なし`.

## Review Checklist

- Does every screen include VIEW, INPUT, and ACTION?
- Does every listed ACTION have a matching cloud?
- Are there any direct screen-to-screen connections?
- Are there any direct operation-to-screen connections?
- Are login and logged-in states separated where needed?
- Are large processes split into meaningful steps?
