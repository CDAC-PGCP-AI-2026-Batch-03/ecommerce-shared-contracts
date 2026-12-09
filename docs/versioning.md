# Versioning

Event schema filenames include an explicit major version (for example,
`order-created.v1.schema.json`). Introduce a new version when an event change
is not backward-compatible; keep existing versions available for consumers
that have not migrated.

Non-event schemas currently use unversioned filenames. Agree on compatibility
and release practices before publishing changes to those contracts.
