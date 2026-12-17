# Quickstart: MVP RSS Reader

## Prerequisites

- The .NET SDK compatible with ASP.NET Core and Blazor WebAssembly
- A modern browser
- PowerShell

## Configuration

Use these default local origins:

- Backend: `http://localhost:5151`
- Frontend: `http://localhost:5213`
- Frontend API base: `http://localhost:5151/api/`

Verify that:

- The frontend configuration points to the backend API.
- The backend CORS policy permits the frontend origin.
- The launch settings use the selected local ports.

## Run the Backend

```powershell
dotnet run --project backend/RSSFeedReader.Api
```

Confirm the backend starts on the configured port.

## Run the Frontend

Open a second terminal:

```powershell
dotnet run --project frontend/RSSFeedReader.UI
```

Open `http://localhost:5213` in the browser.

## Validate Add and View

1. Open the application with no existing subscriptions.
2. Enter `https://www.bcb.gov.br/acessoinformacao/rss`.
3. Submit the entry.
4. Confirm that the URL appears immediately in the subscription list.
5. Submit another non-empty text value.
6. Confirm that both entries remain visible.
7. Submit only spaces or leave the entry empty.
8. Confirm that no empty subscription is added.
9. Restart the backend and confirm that subscriptions are cleared.

## Validate the API

Use the API contract at `contracts/subscriptions.openapi.yaml` to add and list subscriptions.

- `POST` should add a non-empty URL and return the created subscription.
- `GET` should return all subscriptions retained in the active process.
- A whitespace-only request should be rejected.

## Build Validation

```powershell
dotnet clean backend/RSSFeedReader.Api/RSSFeedReader.Api.csproj
dotnet build backend/RSSFeedReader.Api/RSSFeedReader.Api.csproj

dotnet clean frontend/RSSFeedReader.UI/RSSFeedReader.UI.csproj
dotnet build frontend/RSSFeedReader.UI/RSSFeedReader.UI.csproj
```

## Expected Outcome

The browser shows a simple input and list. Adding a non-empty value updates the list without feed network requests,
feed parsing, persistence, or application restart.
