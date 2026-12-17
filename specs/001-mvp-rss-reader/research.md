# Phase 0 Research: MVP RSS Reader

## Decision: Use ASP.NET Core Web API for subscription operations

**Rationale**: The backend can expose focused add and list operations, own in-memory session state, and provide
an incremental boundary for later persistence and feed fetching.

**Alternatives considered**:

- Blazor alone with component state: rejected because stakeholder architecture specifies a separate API backend
  and the MVP should demonstrate frontend/backend separation.
- Database storage: rejected because the feature requires only session-lifetime storage and persistence is
  explicitly deferred.

## Decision: Use Blazor WebAssembly for the user interface

**Rationale**: The stakeholder stack requires Blazor WebAssembly, and C# components provide a straightforward UI
for URL entry and list display.

**Alternatives considered**:

- Server-rendered Blazor: rejected because the approved target is Blazor WebAssembly.
- Separate JavaScript framework: rejected because it does not use the selected project stack.

## Decision: Store subscription URLs in an in-memory collection

**Rationale**: A process-lifetime collection meets the requirement to retain entries during the active session
and avoids premature database complexity.

**Alternatives considered**:

- Browser local storage: rejected because the stakeholder responsibilities assign storage to the backend.
- SQLite or EF Core: rejected as unnecessary for MVP scope and deferred in the constitution.

## Decision: Do not validate or fetch feed URLs in the MVP

**Rationale**: The specification and stakeholder goals explicitly defer URL validation, feed parsing, and network
operations.

**Alternatives considered**:

- Validate as an absolute HTTP URL: rejected because it would add behavior outside the MVP requirements.
- Fetch and parse each feed: rejected because it is an Extended-MVP feature.

## Decision: Use two local API operations: add and list

**Rationale**: One operation creates a subscription and one operation returns all session subscriptions. These
map directly to the independent add and view user journeys.

**Alternatives considered**:

- A single upsert/list response operation: rejected because separate contracts are easier to test and evolve.
- REST entity identifiers and deletion: rejected because removal is outside MVP scope.

## Decision: Restrict CORS to configured local frontend origins

**Rationale**: The project constitution requires explicit CORS rules, while the stakeholder documentation
identifies separate backend and frontend ports.

**Alternatives considered**:

- Allow any origin: rejected because it conflicts with the security constitution.
- Disable CORS completely: rejected because the configured frontend and backend run on separate origins.

## Resolved Clarifications

- Backend port: use `http://localhost:5151` by default.
- Frontend port: use `http://localhost:5213` by default.
- API base URL: read from frontend configuration instead of hard coding.
- Target framework: use the installed .NET SDK 10.0.405-compatible project settings when creating projects.
- Test framework: add xUnit when implementation tests are created.
