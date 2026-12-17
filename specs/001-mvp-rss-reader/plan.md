# Implementation Plan: MVP RSS Reader

**Branch**: `001-mvp-rss-reader` | **Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md)

## Summary

Build a minimal local subscription manager that lets one user enter a feed URL and immediately see it in an
in-memory subscription list. The implementation uses an ASP.NET Core Web API for subscription operations and a
Blazor WebAssembly frontend for user interaction. MVP scope excludes fetching or validating feeds, persistence,
removal, refresh, and background processing.

## Technical Context

**Language/Version**: C# on the installed .NET SDK 10.0.405

**Primary Dependencies**: ASP.NET Core Web API and Blazor WebAssembly

**Storage**: In-memory process collection; subscriptions are discarded when the backend stops

**Testing**: xUnit for backend and integration behavior; browser or Blazor component testing can be added when
infrastructure is established

**Target Platform**: Local Windows, macOS, and Linux development environments

**Project Type**: Separate web frontend and Web API backend

**Performance Goals**: The add/view workflow completes immediately for a local proof of concept; no production
load target is required

**Constraints**: No feed network operations, URL validation, database persistence, authentication, or production
hardening in MVP scope

**Scale/Scope**: One local user and a small session-lifetime in-memory subscription list

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- MVP scope is limited to add and list subscriptions: **PASS**
- In-memory storage is used: **PASS**
- ASP.NET Core and Blazor responsibilities remain separated: **PASS**
- CORS must be explicitly restricted to configured frontend origins: **PASS**, with local origins only
- Configuration must come from project configuration: **PASS**
- Build, test, and browser validation gates will be documented: **PASS**
- Feed fetching and content rendering are excluded from this feature: **PASS**
- Any future URL network behavior must include validation and bounded HTTP safeguards: **Deferred**, no network
  behavior in MVP scope

## Post-Design Constitution Re-check

*GATE: Re-evaluated after Phase 1 design.*

- Scope remains limited to add and list operations: **PASS**
- Session-lifetime in-memory storage is documented: **PASS**
- No feed fetching, persistence, removal, or polling appears in contracts or data model: **PASS**
- Separate frontend and backend source areas are preserved: **PASS**
- API configuration and CORS requirements remain explicit: **PASS**
- Contract rejects only empty or whitespace-only input, with no network URL validation: **PASS**

## Project Structure

### Documentation (this feature)

```text
specs/001-mvp-rss-reader/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── subscriptions.openapi.yaml
├── spec.md
└── checklists/
    └── requirements.md
```

### Source Code (repository root)

```text
backend/
└── RSSFeedReader.Api/
    ├── Models/
    ├── Services/
    ├── Properties/
    └── Program.cs

frontend/
└── RSSFeedReader.UI/
    ├── Pages/
    ├── Layout/
    ├── Services/
    └── wwwroot/

tests/
├── RSSFeedReader.Api.IntegrationTests/
└── RSSFeedReader.UI.Tests/

specs/001-mvp-rss-reader/
```

**Structure Decision**: Use the web application structure from the stakeholder technology stack. Keep API
subscription state in the backend and presentation/list behavior in Blazor. This enables future persistence and
feed operations without coupling MVP UI state to external network behavior.

## Complexity Tracking

> No constitution violations require justification.
