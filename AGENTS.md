# AGENTS.md - Project-2026

## Project Overview

.NET 10 Blazor Server + WebAssembly hybrid app with PostgreSQL. Vietnamese-language astrology/horoscope site with admin panel.

**Structure:**
- `Web/Web/` — Server project (API, Blazor Server, Razor Pages, Controllers)
- `Web/Web.Client/` — WASM client project (shared components, admin nav)
- `Web/Web/wwwroot/` — Static assets (CSS, JS, TinyMCE libs)
- `Web/Web/vite-project/` — Tailwind CSS build pipeline

## Build / Run / Test

```bash
# Build
dotnet build Web/Web/Web.csproj

# Run (dev server with hot reload)
dotnet watch run --project Web/Web/Web.csproj

# Run (no hot reload)
dotnet run --project Web/Web/Web.csproj

# EF Core migrations
dotnet ef migrations add <Name> --project Web/Web/Web.csproj
dotnet ef database update --project Web/Web/Web.csproj

# No test framework configured yet
```

## CSS Pipeline

Tailwind v4 built via Vite. Source: `Web/Web/vite-project/src/css/`
- `style.css` — main entry, imports theme.css
- `theme.css` — `@theme inline` mappings + `:root` / `[data-theme="admin"]` variables

```bash
cd Web/Web/vite-project
npm install
npm run dev    # watch mode
npm run build  # production build
```

Output goes to `Web/Web/wwwroot/app.css` (auto-served by `MapStaticAssets()`).

**Theme colors** use CSS custom properties — never hardcode colors. Use Tailwind classes like `bg-primary`, `text-on-surface`, `border-outline-variant`. Admin theme activated via `data-theme="admin"` attribute.

## Code Style

### C# Conventions
- **Target:** .NET 10, nullable enabled, implicit usings enabled
- **Naming:** PascalCase for types/members, camelCase for locals/parameters, `_camelCase` for private fields
- **Async:** All I/O methods async with `Async` suffix. Use `await` consistently.
- **Nullability:** Nullable reference types enabled. Use `?` for nullable, `default!` only for DI-injected fields set by framework.
- **Error handling:** try/catch with specific exceptions. Show user-friendly toast messages. Never swallow exceptions silently.

### Blazor Conventions
- **Render mode:** Pages use `@rendermode InteractiveServer` + `@attribute [StreamRendering]`
- **Components:** PascalCase filenames. Place in `Components/Pages/<area>/` or `Components/Shared/`
- **_Imports.razor:** Per-area imports. Admin area has its own `_Imports.razor` with `@layout AdminLayout`
- **Scoped CSS:** Use `.razor.css` files for component-scoped styles (keyframes only)
- **Event handlers:** Use `InvokeAsync(StateHasChanged)` when calling from non-Blazor events (service callbacks, timers)
- **Toast/ConfirmDialog:** Inject `ToastService` / `ConfirmDialogService` via DI. Services are scoped.

### Database
- **EF Core:** Use `IDbContextFactory<AppDBContext>` (injected as `DbFactory` in _Imports)
- **Pattern:** Always `using var context = DbFactory.CreateDbContext();` per operation
- **Database:** PostgreSQL via Npgsql. Connection string from `appsettings.json` key `DBContext`

### API Controllers
- **Location:** `Web/Web/Controllers/`
- **Pattern:** `[ApiController]` + `[Route("api/...")]`
- **Static files:** `FileServer/` served at `/contents` path

### TinyMCE
- **Package:** TinyMCE.Blazor v2.2.1 + TinyMCE v8.4.0 (self-hosted)
- **Script:** `_content/TinyMCE.Blazor/tinymce-blazor.js` in App.razor
- **Local lib:** `wwwroot/lib/tinymce/tinymce.min.js`
- **Usage:** `<Editor LicenseKey="gpl" ScriptSrc="@Assets[\"lib/tinymce/tinymce.min.js\"]" @bind-Value="..." Field="@(() => ...)" Conf="@config" />`
- **Image upload:** `POST /api/tinymce/upload-image` → saves to `wwwroot/FileServer/img/`

### File Manager
- **Package:** HGO.ASPNetCore.FileManager v1.0.7 (requires jQuery via CDN)
- **Root:** `wwwroot/FileServer`
- **Controller:** `FileManagerController` with `HgoApi` action
- **Page:** Razor Page at `Pages/FileExplorer.cshtml` (route: `/admin/file-explorer`)

### Seed Data
- **Location:** `Web/Web/Data/PostSeeder.cs` (static class)
- **Library:** Bogus v35.6.5
- **Marker:** "[Seed Data]" in title for identification/cleanup

## Key Services

| Service | Scope | Purpose |
|---------|-------|---------|
| `ToastService` | Scoped | Show notifications (success/error/warning/info) |
| `ConfirmDialogService` | Scoped | Async confirmation dialogs |
| `IDbContextFactory<AppDBContext>` | Scoped | Create DbContext instances |
| `IFileManagerCommandsProcessor` | Scoped | HGO file operations |

## Important Paths

| Path | Purpose |
|------|---------|
| `Web/Web/Components/Layout/AdminLayout.razor` | Admin layout (wraps all admin pages) |
| `Web/Web/Components/Layout/MainLayout.razor` | Public site layout |
| `Web/Web/Components/Pages/Admin/` | Admin pages |
| `Web/Web/Components/Pages/User/` | Public pages |
| `Web/Web/Components/Shared/` | Shared components (Toast, ConfirmDialog) |
| `Web/Web/Services/` | Service classes |
| `Web/Web/Utilities/` | Utility classes (AppUtilities.GenerateSlug) |
| `Web/Web.Client/Components/Layout/AdminNavMenu.razor` | Admin navigation menu |
| `Web/Web/vite-project/src/css/theme.css` | Theme CSS variables |

<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **WEB_TU_VI** (19887 symbols, 49873 relationships, 300 execution flows). Use the GitNexus MCP tools to understand code, assess impact, and navigate safely.

> Index stale? Run `node .gitnexus/run.cjs analyze` from the project root — it auto-selects an available runner. No `.gitnexus/run.cjs` yet? `npx gitnexus analyze` (npm 11 crash → `npm i -g gitnexus`; #1939).

## Always Do

- **MUST run impact analysis before editing any symbol.** Before modifying a function, class, or method, run `impact({target: "symbolName", direction: "upstream"})` and report the blast radius (direct callers, affected processes, risk level) to the user.
- **MUST run `detect_changes()` before committing** to verify your changes only affect expected symbols and execution flows. For regression review, compare against the default branch: `detect_changes({scope: "compare", base_ref: "ui"})`.
- **MUST warn the user** if impact analysis returns HIGH or CRITICAL risk before proceeding with edits.
- When exploring unfamiliar code, use `query({search_query: "concept"})` to find execution flows instead of grepping. It returns process-grouped results ranked by relevance.
- When you need full context on a specific symbol — callers, callees, which execution flows it participates in — use `context({name: "symbolName"})`.
- For security review, `explain({target: "fileOrSymbol"})` lists taint findings (source→sink flows; needs `analyze --pdg`).

## Never Do

- NEVER edit a function, class, or method without first running `impact` on it.
- NEVER ignore HIGH or CRITICAL risk warnings from impact analysis.
- NEVER rename symbols with find-and-replace — use `rename` which understands the call graph.
- NEVER commit changes without running `detect_changes()` to check affected scope.

## Resources

| Resource | Use for |
|----------|---------|
| `gitnexus://repo/WEB_TU_VI/context` | Codebase overview, check index freshness |
| `gitnexus://repo/WEB_TU_VI/clusters` | All functional areas |
| `gitnexus://repo/WEB_TU_VI/processes` | All execution flows |
| `gitnexus://repo/WEB_TU_VI/process/{name}` | Step-by-step execution trace |

## CLI

| Task | Read this skill file |
|------|---------------------|
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->
