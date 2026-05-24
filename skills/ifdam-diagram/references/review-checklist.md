# IFDAM Review Checklist

Use this checklist after creating or editing an IFDAM diagram.

## Screen Checks

- Every screen is a `rectangle`.
- Every screen has `VIEW`, `INPUT`, and `ACTION`.
- `VIEW` contains only displayed information.
- `INPUT` contains only editable or selectable fields.
- `ACTION` contains only user operations.
- If there is no input, `INPUT` says `なし`.

## Operation Checks

- Every in-scope ACTION has a matching `cloud`.
- The cloud text describes the concrete operation.
- Button clicks, link clicks, selections, and submissions are separate clouds when they lead to different processing.
- The cloud is not connected directly to the next screen.

## Processing Checks

- Every cloud connects to a `usecase` process node.
- If no processing is needed, the process node says `処理なし`.
- Large processes are split when the distinction changes requirements.
- Good split candidates include session check, authentication, authorization, validation, persistence, external service call, and display preparation.

## Connection Checks

- Use only `screen -> operation -> process -> next screen`.
- No direct `screen -> screen` connections.
- No direct `screen -> process` connections.
- No direct `operation -> screen` connections.
- Branch labels are clear, such as success/failure or yes/no.

## Split Checks

- The diagram fits the chosen documentation medium.
- The diagram has roughly 3-5 screens or fewer.
- The diagram has roughly 5-8 operations or fewer.
- The diagram has roughly 6-10 processes or fewer.
- Login state, role, permission, or data state differences are separated when they change VIEW, INPUT, or ACTION.
