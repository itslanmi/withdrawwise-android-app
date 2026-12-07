# Architecture

WithdrawWise is a single-Activity Jetpack Compose app. Business rules sit in a pure-Kotlin `:domain` module, and
Android concerns sit in `:app`. This doc covers how the pieces fit together and why each was chosen.

## Modules

```mermaid
flowchart LR
    subgraph app [":app (Android)"]
        UI["Compose screens"] --> VM["ViewModels<br/>StateFlow&lt;UiState&gt;"]
        Worker["SummaryWorker<br/>(WorkManager)"]
        Data["Repositories<br/>Room · DataStore · JSON assets"]
        DI["Hilt modules"]
    end
    subgraph domain [":domain (pure Kotlin)"]
        Models["Money · Bank · Atm · Withdrawal"]
        Engine["FeeCalculator · InsightsCalculator"]
        UseCases["WithdrawalLogger · SummaryPlanner"]
        Ports["Repository interfaces"]
    end
    VM --> UseCases
    VM --> Engine
    Worker --> UseCases
    Data -. implements .-> Ports
    UseCases --> Ports
```

| Module | Depends on | Contents |
|---|---|---|
| `:domain` | Kotlin stdlib, coroutines, `javax.inject` | Value types, fee and insights maths, use cases, repository **interfaces** |
| `:app` | `:domain`, AndroidX, Google Play services | UI, ViewModels, repository **implementations**, DI, background work |

**Why split it?** `:domain` has no Android classes, so its tests run on the plain JVM in milliseconds with no
emulator and no Robolectric. The fee rules, the most important logic, can't accidentally depend on UI or
framework code. It's the same idea as keeping a service layer free of HTTP and ORM types in a backend.

## Layers inside `:app`

```
io.github.itslanmi.withdrawwise
├── MainActivity, AppViewModel     entry point: theme, splash, onboarding gate, deep links
├── WithdrawWiseApplication        Hilt root, WorkManager config, schedules summaries
├── di/                            Hilt module: database, DataStore, Clock, repository bindings
├── data/                          repository implementations
│   ├── db/                        Room entity, DAO, database, mappers
│   ├── seed/                      SeedParser (JSON → domain models)
│   ├── AssetDirectoryRepository   banks and ATMs from assets
│   ├── RoomWithdrawalRepository   withdrawals
│   ├── DataStorePreferencesRepository  profile and settings
│   └── LocationProvider           Fused Location wrapper
├── feature/                       one package per screen: Screen.kt + ViewModel.kt (+ sheets)
│   ├── onboarding/ map/ log/ history/ insights/ profile/
├── notification/                  SummaryWorker, scheduler, notifier
└── ui/
    ├── theme/                     colours, typography, shapes, ExtendedColors
    ├── components/                shared design-system composables
    ├── model/                     UI models (AtmUi: ATM + bank + fee quote + distance)
    └── navigation/                type-safe routes, bottom-bar destinations
```

A backend comparison, if that's your background:

| Android piece | Backend analogy |
|---|---|
| Composable screen | View/template, but a function of state and re-run whenever that state changes |
| `ViewModel` | Controller/presenter that survives screen rotation and owns a coroutine scope |
| `StateFlow<UiState>` | An observable value: the screen subscribes and redraws on every new value |
| Repository | Repository/DAO layer |
| Room | A thin ORM over SQLite with compile-time-checked SQL |
| DataStore | Small transactional key-value store (replaces SharedPreferences) |
| Hilt | Compile-time dependency injection, like Dagger/Spring with no reflection at runtime |
| WorkManager | Persistent job scheduler that survives reboots and respects battery limits |

## Unidirectional data flow

Every screen follows the same loop. **State flows down, events flow up.**

```mermaid
sequenceDiagram
    participant S as LogWithdrawalSheet
    participant VM as HistoryViewModel
    participant L as WithdrawalLogger (:domain)
    participant R as RoomWithdrawalRepository
    participant DB as Room / SQLite

    S->>VM: onLog(atmId, 100 €)
    VM->>L: log(atmId, amount)
    L->>L: FeeCalculator.quote() + nearestFreeAtm()
    L->>R: add(withdrawal)
    R->>DB: INSERT
    DB-->>R: Flow<List<Entity>> emits
    R-->>VM: observeAll() emits
    VM-->>S: new HistoryUiState (list, month totals)
```

- ViewModels expose **one** `StateFlow<XxxUiState>`, built with `combine(...)` over repository flows and
  `stateIn(viewModelScope, WhileSubscribed(5_000))`. The 5-second grace period keeps the flow alive across a
  screen rotation without restarting the database query.
- Composables are mostly **stateless**: they take state and lambdas. The `XxxScreen(viewModel)` wrapper is the
  only place that touches the ViewModel, so the content composables are easy to preview.
- One-off events, such as the map's "logged, show a snackbar" and "focus this ATM", go through a `Channel`
  rather than the state, so they aren't replayed after rotation.
- Nothing writes to the UI directly. The database emits, and the UI follows. After you log a withdrawal, the
  map's "Fees this month" chip, History and Insights all update because they observe the same table.

## Persistence

| Data | Store | Why |
|---|---|---|
| Withdrawals | **Room** (`withdrawals` table) | Relational, queried by date, observed as a `Flow` |
| Profile: bank, name, theme, notification toggles, onboarding flag | **DataStore Preferences** | A few typed keys, transactional, coroutine-based |
| Banks and ATMs | **JSON in `assets/`** | Read-only demo data, versioned with the code |

- Room's schema is exported to [`app/schemas`](../app/schemas) and checked into git, so future migrations can be
  written and tested against the real previous schema.
- Money is stored as cents (`INTEGER`) and timestamps as epoch millis.
- Nothing leaves the device. There is no backend, account or analytics.

## Dependency injection

`di/DataModule.kt` provides the singletons (database, DAO, DataStore, `Clock`) and binds each domain interface to
its implementation:

```kotlin
@Binds abstract fun withdrawals(impl: RoomWithdrawalRepository): WithdrawalRepository
```

`Clock` is injected, never `Instant.now()`. Tests use `Clock.fixed(...)`, which makes the date maths in
insights, sample data and summary scheduling deterministic.

## Navigation

- Four top-level tabs, defined as `@Serializable` objects (`MapRoute`, `HistoryRoute`, `InsightsRoute`,
  `ProfileRoute`). Navigation Compose turns them into type-safe routes, with no string paths to mistype.
- Tab switches use `saveState`/`restoreState`, so each tab keeps its scroll position and map camera.
- The log, picker and ATM detail are **bottom sheets** over the current tab, not separate destinations.
- Onboarding isn't a route. `MainActivity` shows either onboarding or the main app, based on
  `AppViewModel.uiState`, after the splash screen.
- A notification opens `MainActivity` with an extra (`EXTRA_OPEN_TAB`), handled in both `onCreate` and
  `onNewIntent` so it works whether or not the app is already running.

## Background work: summaries

```mermaid
flowchart LR
    App["Application.onCreate"] -->|"enqueueUniquePeriodicWork(KEEP)"| WM["WorkManager<br/>daily job ~09:00"]
    WM --> W["SummaryWorker"]
    W --> P["SummaryPlanner (:domain)<br/>Monday? 1st of month? enabled?"]
    P -->|due| N["SummaryNotifier<br/>totals for the closed period"]
```

- A single daily periodic job instead of exact alarms. It survives reboots and Doze and needs no
  `SCHEDULE_EXACT_ALARM` permission. A few minutes' delay doesn't matter for a summary.
- `SummaryPlanner` is pure Kotlin: given today's date and the user's settings, it returns which summaries are
  due and their date ranges. That's the part that needs tests, and it has them.
- The default WorkManager initializer is removed from the manifest so the app can supply a `HiltWorkerFactory`
  (workers get constructor injection like everything else).

## Location and maps

- `LocationProvider` wraps the Fused Location Provider as a suspend function. It returns `null` when permission
  is missing or the location is unavailable, so callers handle the "no location" case explicitly.
- Distances are only shown when you're inside the Ljubljana bounds. Otherwise "Nearest free" would measure from
  another city and every ATM would read "300 km".
- The Maps API key comes from `local.properties` or the `MAPS_API_KEY` environment variable and is injected as
  a manifest placeholder. `BuildConfig.HAS_MAPS_KEY` lets the UI show a friendly notice instead of a grey map.
  See [DEVELOPMENT.md](DEVELOPMENT.md#google-maps-api-key).

## Testing

| Suite | Module | What it covers |
|---|---|---|
| `MoneyTest` | `:domain` | Euro-to-cent conversion without float drift, Slovenian formatting, sums |
| `FeeCalculatorTest` | `:domain` | Own bank, partners, other banks, surcharges, percentage + min/max, nearest free, haversine distance |
| `WithdrawalLoggerTest` | `:domain` | Logging, editing, alternative distance, sample-data shape (incl. recent entries) |
| `InsightsCalculatorTest` | `:domain` | Week, month and year ranges, comparisons, buckets, avoidable fees, top ATMs |
| `SummaryPlannerTest` | `:domain` | Mondays, the 1st, toggles, no duplicates, catching up a missed day |
| `SeedDataTest` | `:app` | Seed JSON integrity: unique IDs, valid references, coordinates within the city |
| `AtmUiTest` | `:app` | Accent-insensitive search, distance formatting |

Domain tests use small in-memory fakes of the repository interfaces, not mocks. Run all of them with
`./gradlew test`. CI also runs Spotless (ktlint + Compose rules) and Android Lint on every push.

## Build and tooling choices

| Choice | Reason |
|---|---|
| Version catalog (`gradle/libs.versions.toml`) | One place for every dependency version |
| KSP instead of kapt | Faster annotation processing for Hilt and Room |
| AGP 9 built-in Kotlin | No separate `kotlin-android` plugin to keep in sync |
| Configuration cache + build cache | Faster incremental builds |
| R8 with resource shrinking | The release APK carries only what's used |
| Spotless + ktlint + Compose rules | Formatting isn't a review topic, and Compose anti-patterns are caught early |
