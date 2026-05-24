---
name: ifdam-diagram
description: Use when creating or reviewing IFDAM diagrams for application screens, operations, processing, and screen transitions. Produces PlantUML and SVG using rectangle screens, cloud operation nodes, and usecase processing nodes.
---

# IFDAM Diagram

Use this skill to create or review IFDAM diagrams.

## Workflow

1. Identify the target user goal or flow.
2. Split the diagram if it would exceed 3-5 screens.
3. Represent each screen as a `rectangle`.
4. Put `VIEW`, `INPUT`, and `ACTION` inside every screen.
5. Represent each operation from ACTION as a `cloud`.
6. Represent processing as a `usecase`.
7. Connect only in this order: `screen -> action -> process -> next screen`.
8. Generate `.puml` first.
9. Render `.svg` with PlantUML.
10. Run `plantuml -checkonly`.

## Hard Rules

- Do not connect screen to screen directly.
- Do not connect screen to process directly.
- Do not connect action to screen directly.
- If a screen lists an ACTION, create a matching cloud unless the action is intentionally out of scope.
- If there is no processing step after an operation, write `処理なし` as the process node.
- Split login and logged-in screens when VIEW, INPUT, or ACTION differs.
- Split large processes into meaningful smaller processes such as session check, authentication, validation, persistence, and display preparation.

## References

- Full notation rules: `references/notation.md`
- Diagram split policy: `references/split-policy.md`
- PlantUML conventions: `references/plantuml.md`
- Review checklist: `references/review-checklist.md`
