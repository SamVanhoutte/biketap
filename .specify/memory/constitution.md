<!--
  Sync Impact Report
  Version change: 1.0.0 → 1.1.0
  Modified principles: None
  Added sections: Core Principle VII (Mobile-First Responsive Design)
  Removed sections: None
  Templates requiring updates:
    - .specify/templates/plan-template.md ✅ reviewed (no updates needed, template is generic)
    - .specify/templates/spec-template.md ✅ reviewed (no updates needed, template is generic)
    - .specify/templates/tasks-template.md ✅ reviewed (no updates needed, template is generic)
  Follow-up TODOs: None
-->

# Biketap Constitution

## Core Principles

### I. Blazor Server-Side Only

All front-end UI MUST be built using ASP.NET Blazor Server-Side rendering.
No Blazor WebAssembly, no standalone SPA frameworks (React, Angular, Vue, etc.),
and no static HTML pages are permitted for application screens.

- Every user-facing page MUST be a Blazor `.razor` component served via a
  persistent SignalR connection.
- Client-side interactivity MUST be handled through Blazor's server-side
  component model; direct JavaScript interop is permitted only when no
  MudBlazor or Blazor-native equivalent exists, and MUST be documented
  with justification.

### II. MudBlazor for All UI Components

MudBlazor MUST be the sole component library for all user interface elements.
No raw HTML/CSS component authoring is permitted when a MudBlazor component
covers the use case.

- Layout, navigation, forms, tables, dialogs, and notifications MUST use
  MudBlazor components (`MudLayout`, `MudNavMenu`, `MudForm`, `MudTable`,
  `MudDialog`, `MudSnackbar`, etc.).
- Custom styling MUST extend MudBlazor's theming system
  (`MudThemeProvider`) rather than introducing standalone CSS frameworks.
- If MudBlazor lacks a component for a specific need, a custom Razor
  component MAY be created but MUST follow MudBlazor conventions and be
  wrapped as a reusable component.

### III. Azure Table Storage for All Persistence

All application data MUST be stored in Azure Table Storage. No relational
databases, document databases, or other storage engines are permitted.

- Every persisted entity MUST implement `ITableEntity` (or inherit from
  `TableEntity`) with clearly defined `PartitionKey` and `RowKey` strategies
  documented at the entity level.
- Data access MUST use the `Azure.Data.Tables` SDK (`TableClient` /
  `TableServiceClient`); no legacy `WindowsAzure.Storage` references are
  permitted.
- For local development, Azurite MUST be used as the Table Storage emulator.
- Entity design MUST account for Azure Table Storage constraints: 1 MB
  entity size limit, 255-property limit, no cross-partition transactions,
  and eventual consistency.

### IV. No Separate API Layer

There MUST NOT be a separate Web API, REST API, gRPC service, or any other
backend-as-a-service project. The Blazor Server application is both front end
and back end.

- Business logic MUST live in service classes within the same Blazor Server
  project (or in a shared class library project referenced by it).
- Data flows directly from Blazor components → injected services →
  Azure Table Storage, with no HTTP intermediary.
- If cross-cutting concerns (auth, caching, logging) are needed, they MUST
  be implemented as middleware or DI-registered services within the single
  hosting process.

### V. Dependency Injection for All Services

All business logic, data access, and infrastructure concerns MUST be
encapsulated in service classes registered via ASP.NET Core's built-in
dependency injection container.

- Services MUST be defined as interfaces with concrete implementations
  (e.g., `IRideService` / `RideService`) to support testability.
- Service lifetimes MUST be chosen intentionally: `Scoped` for per-circuit
  services (default for Blazor Server), `Singleton` for stateless shared
  services, `Transient` only when justified.
- Blazor components MUST NOT contain business logic directly; they MUST
  delegate to injected services via `@inject` or `[Inject]`.
- Configuration values (connection strings, feature flags) MUST be injected
  via `IOptions<T>` or `IConfiguration`, never hard-coded.

### VI. Simplicity and YAGNI

Every feature, abstraction, and dependency MUST justify its existence. Do not
build what is not yet needed.

- Prefer the simplest implementation that satisfies current requirements.
- Avoid premature abstraction layers (repositories, CQRS, mediator patterns)
  unless the complexity is proven necessary and documented.
- The solution MUST contain the minimum number of projects required; adding
  a new project MUST be justified in the implementation plan.
- Third-party NuGet packages beyond the core stack (ASP.NET, MudBlazor,
  Azure.Data.Tables) MUST be justified before adoption.

### VII. Mobile-First Responsive Design

All front-end code MUST be compatible with mobile browsers. Responsive
design is a mandatory requirement for every user-facing screen.

- Every page and component MUST be usable on viewports as small as 320 px
  wide (standard mobile minimum) without horizontal scrolling or clipped
  content.
- Layouts MUST use MudBlazor's responsive grid system (`MudGrid`,
  `MudItem`) with appropriate breakpoint configurations rather than
  fixed-width layouts.
- Touch targets (buttons, links, interactive elements) MUST meet a minimum
  size of 44 × 44 CSS pixels to ensure usability on touch screens.
- Navigation MUST adapt to small screens (e.g., collapsible drawer /
  hamburger menu via `MudDrawer`) rather than relying on wide desktop
  navigation bars.
- All forms MUST use appropriate mobile input types (e.g., `InputType`
  for e-mail, telephone, numeric fields) to trigger the correct on-screen
  keyboard.
- Components MUST be tested visually at mobile (≤ 600 px), tablet
  (601–960 px), and desktop (> 960 px) breakpoints during development.
- No feature is considered complete unless it renders correctly and is
  fully functional on the latest versions of Safari (iOS) and Chrome
  (Android) mobile browsers.

## Technology Stack

The following technology stack is mandated for all Biketap development:

| Layer             | Technology                          | Package / SDK                  |
|-------------------|-------------------------------------|--------------------------------|
| **Runtime**       | .NET 8+ (latest LTS preferred)      | `Microsoft.NET.Sdk.Web`        |
| **UI Framework**  | ASP.NET Blazor Server               | `Microsoft.AspNetCore.App`     |
| **Component Lib** | MudBlazor                           | `MudBlazor`                    |
| **Data Storage**  | Azure Table Storage                 | `Azure.Data.Tables`            |
| **Local Dev**     | Azurite (Table Storage emulator)    | npm `azurite` or Docker image  |
| **Testing**       | xUnit + bUnit (Blazor component tests) | `xunit`, `bunit`           |
| **IDE**           | Visual Studio / VS Code / Rider     | —                              |

- The solution file MUST reside at `src/Biketap.sln`.
- The primary Blazor Server project MUST be named `Biketap.Web`.
- Shared models and services MAY reside in a `Biketap.Core` class library
  if separation is warranted, but this is not required by default.
- Test projects MUST follow the naming convention `Biketap.*.Tests`.

## Development Workflow

All contributors MUST follow these workflow requirements:

- **Branch strategy**: Feature branches off `main`; naming convention
  `<issue#>-<short-description>` (e.g., `12-add-ride-tracking`).
- **Build validation**: The project MUST compile with zero warnings treated
  as errors (`<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`).
- **Code style**: Follow standard .NET / C# conventions; an `.editorconfig`
  MUST be present in the repository root to enforce formatting.
- **Testing**: Unit tests for all service logic; bUnit tests for component
  behavior when interactive logic is non-trivial. Tests MUST pass before
  merge.
- **Configuration**: Use `appsettings.json` / `appsettings.Development.json`
  and user-secrets for local development. Connection strings MUST NOT be
  committed to source control.

## Governance

This constitution is the authoritative source of architectural and process
decisions for the Biketap project. It supersedes all other documentation in
cases of conflict.

- **Amendments**: Any change to this constitution MUST be documented with a
  version bump, rationale, and updated `Last Amended` date.
- **Versioning**: MAJOR.MINOR.PATCH semantic versioning. MAJOR for principle
  removals or incompatible changes, MINOR for additions, PATCH for
  clarifications.
- **Compliance**: All implementation plans MUST include a Constitution Check
  gate verifying adherence to these principles before work begins.
- **Exceptions**: Any deviation from these principles MUST be explicitly
  justified in the relevant plan or spec document and approved before
  implementation.

**Version**: 1.1.0 | **Ratified**: 2026-02-19 | **Last Amended**: 2026-02-19
