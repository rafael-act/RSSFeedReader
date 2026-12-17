# RSS Feed Reader

A proof-of-concept RSS/Atom feed reader focused on a simple, incremental MVP: managing a list of feed subscriptions.

The initial MVP demonstrates subscription management with an ASP.NET Core Web API backend and a Blazor WebAssembly frontend. It intentionally does not fetch, parse, or validate feeds.

## MVP Features

- Add a feed subscription by URL
- Display all subscriptions in a simple list
- Keep subscriptions in memory for the life of the application

## Project Scope

### Current MVP

- No feed fetching or RSS/Atom parsing
- No URL validation or error handling for network operations
- No database or persistent storage
- No subscription removal

### Extended MVP

- Manually refresh feeds
- Display feed item titles and links
- Show a basic failed-to-load message

### Future Enhancements

- Database persistence
- Remove subscriptions
- Background polling
- Read/unread tracking
- Feed discovery
- Folders and tags
- OPML import/export
- Search and filtering
- HTML sanitization and rich content rendering

## Technology Stack

- **Backend:** ASP.NET Core Web API
- **Frontend:** Blazor WebAssembly
- **Language:** C# / .NET
- **Target:** Windows, macOS, and Linux
- **Future feed parsing:** `System.ServiceModel.Syndication`
- **Future persistence:** Entity Framework Core with SQLite
- **Future testing:** xUnit

## Architecture

```text
RSSFeedReader/
├── backend/
│   └── RSSFeedReader.Api/
├── frontend/
│   └── RSSFeedReader.UI/
└── StakeholderDocuments/
    ├── AppFeatures.md
    ├── ProjectGoals.md
    └── TechStack.md
```

The frontend communicates with the backend over HTTP. The backend owns subscription data and exposes API endpoints for adding and listing subscriptions.

## Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download) compatible with the project target framework
- A modern web browser
- PowerShell 7 or Windows PowerShell

Check the installed SDK:

```powershell
dotnet --info
```

## Getting Started

> The application is under development. The commands below assume the planned project structure described in this repository.

### Run the backend

```powershell
dotnet run --project backend/RSSFeedReader.Api
```

The backend uses `http://localhost:5151` by default.

### Run the frontend

Open a second terminal:

```powershell
dotnet run --project frontend/RSSFeedReader.UI
```

The frontend uses `http://localhost:5213` by default.

Open the frontend URL in your browser.

## Local Configuration

Keep these locations consistent:

- Backend: `backend/RSSFeedReader.Api/Properties/launchSettings.json`
- Frontend: `frontend/RSSFeedReader.UI/Properties/launchSettings.json`
- Frontend API URL: `frontend/RSSFeedReader.UI/wwwroot/appsettings.json`
- Backend CORS policy: `backend/RSSFeedReader.Api/Program.cs`

Example frontend API configuration:

```json
{
  "ApiBaseUrl": "http://localhost:5151/api/"
}
```

Example backend CORS configuration:

```csharp
.WithOrigins("http://localhost:5213", "https://localhost:7025")
```

## Development Checklist

Before testing the MVP:

- [ ] The backend starts without errors
- [ ] The frontend starts without errors
- [ ] `wwwroot/appsettings.json` points to the backend API
- [ ] Backend CORS allows the frontend origin
- [ ] Browser DevTools show no console or network errors
- [ ] A subscription can be added through the UI
- [ ] The updated subscription appears in the list

## Testing the MVP

For the MVP, enter a URL such as:

```text
https://devblogs.microsoft.com/dotnet/feed/
```

The URL is accepted and displayed; no feed request or parsing is expected.

## Building

Clean and build both projects:

```powershell
dotnet clean backend/RSSFeedReader.Api/RSSFeedReader.Api.csproj
dotnet build backend/RSSFeedReader.Api/RSSFeedReader.Api.csproj

dotnet clean frontend/RSSFeedReader.UI/RSSFeedReader.UI.csproj
dotnet build frontend/RSSFeedReader.UI/RSSFeedReader.UI.csproj
```

## Documentation

Additional project requirements are available in:

- [`StakeholderDocuments/AppFeatures.md`](StakeholderDocuments/AppFeatures.md)
- [`StakeholderDocuments/ProjectGoals.md`](StakeholderDocuments/ProjectGoals.md)
- [`StakeholderDocuments/TechStack.md`](StakeholderDocuments/TechStack.md)

## License

License information has not yet been specified.
