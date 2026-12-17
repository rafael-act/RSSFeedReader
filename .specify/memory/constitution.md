<!-- Sync Impact Report
- Version change: 0.0.0 → 1.0.0
- Modified principles: initial scaffold replaced by project-specific principles
- Added sections: Security and Data Handling; Development Workflow and Quality Gates
- Removed sections: none
- Follow-up TODOs: none
-->

# RSS Feed Reader Constitution

## Core Principles

### I. MVP Scope Is the Delivery Baseline (NON-NEGOTIABLE)

MVP work MUST implement only URL subscription entry and immediate display of the subscription list.
MVP implementations MUST NOT add feed fetching, parsing, validation, persistence, removal, polling, or other
post-MVP behavior unless the approved feature specification assigns that work separately. In-memory storage MUST
be used until persistence is explicitly scoped. UI pages MUST remain focused on the subscription workflow and
MUST remove conflicting template demonstrations before implementation.

This keeps the proof of concept small, understandable, and easy to validate without introducing unplanned
complexity.

### II. Security by Default

The backend MUST enforce explicit CORS rules limited to the configured Blazor frontend origins. Configuration
MUST not contain production secrets, credentials, or untrusted content in source control. Any future HTTP feed
fetching MUST use bounded timeouts, redirect and size limits, and allowlisted protocol handling; it MUST reject
unsupported schemes and MUST NOT expose raw exception details to clients. Feed content MUST be treated as
untrusted and rendered only through safe plain-text or properly sanitized HTML mechanisms.

These controls prevent accidental cross-origin exposure and reduce risk when the project evolves to fetch external
RSS and Atom feeds.

### III. Maintainable Separation and Incremental Architecture

The Blazor frontend MUST own presentation and user interaction, while the ASP.NET Core Web API MUST own API and
subscription operations. Configuration MUST be read from project configuration rather than duplicated as
hard-coded environment-specific values. New capabilities MUST be introduced through small, cohesive components or
services that keep the MVP architecture viable for persistence, feed parsing, and background processing.

Public APIs, component boundaries, configuration keys, and domain models MUST have clear names and concise
documentation that explain their responsibility.

### IV. Code Quality and Reproducible Builds

Every code change MUST compile cleanly and follow the existing C# conventions, nullable reference semantics, and
framework conventions. Public error, cancellation, and resource-handling paths MUST be implemented rather than
left to placeholder behavior. Generated, built, downloaded, or temporary artifacts MUST be excluded from source
control. Dependencies SHOULD be minimal and updated deliberately; a dependency MUST NOT be added when the
framework or standard library provides the required behavior.

Reproducible PowerShell setup and build commands MUST be kept accurate in project documentation as the project
structure changes.

### V. Test and Review Gates

Behavior changes MUST include or update automated tests appropriate to the layer changed. Subscription API
contracts MUST be covered by integration tests, and subscription UI behavior MUST be covered by component or
browser-level tests when the project establishes that test infrastructure. Extended-MVP feed fetching MUST test
success and failure paths, including malformed or unreachable feeds.

Before implementation is considered complete, contributors MUST run relevant tests and builds, verify the frontend
and backend ports match their configuration and CORS rules, and confirm the browser console has no route or
connection errors.

## Security and Data Handling

- Subscription URLs MUST be handled as user input. URL validation MUST be explicit and centralized before network
  operations are introduced.
- MVP in-memory data MUST NOT be represented as durable or private storage; persistence MUST use a documented
  database and migration strategy.
- Logs MUST exclude credentials, authorization data, and unnecessary full URL query strings. Unexpected failures
  MUST be logged with correlation information without exposing sensitive details.
- Dependency supply chain changes MUST be reviewed, and package vulnerabilities SHOULD be resolved before release.
- CORS, API base URL, and listener configuration MUST be kept consistent between launch settings and application
  configuration.

## Development Workflow and Quality Gates

- Features MUST begin with a written specification and dependency-ordered implementation tasks.
- Template demo routes and components MUST be removed before feature implementation when creating a Blazor project.
- All implementation work MUST preserve separation between `frontend/` and `backend/` unless a documented feature
  requires shared code.
- Pull requests and implementation reviews MUST verify scope compliance, security requirements, tests, build
  success, configuration correctness, and user-visible behavior.
- Ambiguity in requirements MUST be resolved in the specification and plan before code changes begin.

## Governance

This constitution supersedes informal project conventions. Amendments require a documented rationale, an updated
constitution version, and a review of affected specifications and implementation tasks. A MINOR version increment
is required for a new or materially expanded principle or section. A MAJOR increment is required for removing or
redefining an existing principle. A PATCH increment is required for clarification or wording-only changes.

At every feature review, the team MUST check compliance with all applicable principles and document justified
exceptions in the corresponding plan or review artifact.

**Version**: 1.0.0 | **Ratified**: 2026-12-17 | **Last Amended**: 2026-12-17
