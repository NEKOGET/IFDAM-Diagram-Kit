# IFDAM Split Policy

Do not make one large IFDAM diagram for the whole application.
Split diagrams by user goal.

## Size Limits

Use these as practical limits:

- Screens: 3-5
- Actions: 5-8
- Processes: 6-10
- Branches: 2-3

If a diagram exceeds these, split it.

## Recommended Split Patterns

### Flow Segment

Use for user-facing flows.

Examples:

- List -> Detail
- Detail -> Login -> Input
- Input -> Confirmation
- Confirmation -> Payment -> Complete

### CRUD

Use for admin or management screens.

Examples:

- List -> Create
- List -> Edit
- List -> Delete Confirmation -> Deleted

Avoid putting create, edit, and delete all in one detailed diagram unless the actions are trivial.

### State Difference

Split screens when state changes VIEW, INPUT, or ACTION.

Examples:

- Guest purchase screen
- Logged-in purchase screen
- Active license proof
- Inactive license proof

### Process Detail

Split large processing into smaller nodes only when it clarifies requirements.

Good candidates:

- Session check
- Authentication
- Input validation
- Payment request
- Persistence
- Identifier or artifact generation
- Display preparation
