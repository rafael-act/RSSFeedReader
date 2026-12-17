# Data Model: MVP RSS Reader

## Subscription

Represents a feed URL entered by a user during the active backend process lifetime.

| Field | Type | Required | Rules |
|---|---|---|---|
| URL | Text | Yes | Trimmed of surrounding whitespace; non-empty; no feed request or validation |

### Lifecycle

1. The user enters text in the frontend.
2. The frontend submits the trimmed non-empty text to the backend.
3. The backend appends the text to its in-memory collection.
4. The list operation returns the current collection order.
5. All entries are discarded when the backend process stops or restarts.

### Validation Rules

- Empty or whitespace-only input MUST be rejected by the UI and backend.
- Non-empty text MUST be retained exactly after surrounding whitespace is removed.
- URL syntax MUST NOT be enforced in this MVP.
- Duplicate entries MAY be retained unless the implementation chooses a deterministic de-duplication rule; the
  feature specification does not require de-duplication.

## State

The state is a process-lifetime collection scoped to the backend application. It is not shared across processes,
browsers, or application restarts and is not persisted to disk or a database.

## Deferred Entities

Feed items, feed metadata, read state, folders, timestamps, and persistence identifiers are excluded from the MVP.
