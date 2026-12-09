
# Contract Versioning Strategy

## Versioning

All shared contracts follow Semantic Versioning:

MAJOR.MINOR.PATCH

### MAJOR
Breaking changes:
- Removing a field.
- Renaming a field.
- Changing a field's data type.
- Making an optional field mandatory.
- Changing the meaning of an existing field.

### MINOR
Backward-compatible additions:
- Adding an optional field.
- Adding a new event type.
- Adding an optional schema property.

### PATCH
Non-breaking corrections:
- Documentation corrections.
- Schema metadata corrections.
- Description improvements.

## Compatibility Policy

1. Existing consumers must not break after compatible updates.
2. Breaking changes require a new major contract version.
3. Dependent services must explicitly declare the contract version they consume.
4. Changes to shared contracts must be reviewed for cross-repository impact.

## Example

v1.0.0 -> v1.1.0: Add optional field.
v1.1.0 -> v2.0.0: Rename an existing required field.
