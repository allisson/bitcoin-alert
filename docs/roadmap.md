# Bitcoin Alert — Implementation Roadmap

**Project:** bitcoin-alert  
**Version:** 1.0  
**Status:** Planned  
**Reference:** `spec.md`

## Development Principles

- Follow the requirements defined in `spec.md`.
- Implement features incrementally.
- Keep each phase independently testable.
- Prioritize reliability over additional features.
- Avoid unnecessary dependencies and abstractions.
- Do not introduce backend infrastructure.
- Keep the application compatible with direct APK distribution.
- Update this roadmap as implementation progresses.
- Do not mark tasks as completed without verifying their acceptance criteria.

---

## Phase 0 — Project Foundation

**Goal:** Establish the Android project, development environment, and initial CI configuration.

### Project setup

- [x] Create the Android project.
- [x] Configure Kotlin and Gradle Kotlin DSL (AGP 9 built-in Kotlin; the Kotlin version comes from the catalog's Kotlin plugins).
- [x] Configure the application ID `io.github.allisson.bitcoinalert` (`spec.md` §6). It is registered in Phase 6 and never changes after the first release. The debug build type uses `applicationIdSuffix = ".debug"`, so debug and release builds coexist on the same device.
- [x] Configure `minSdk = 26` and `targetSdk`/`compileSdk = 37` (`spec.md` §3.1).
- [x] Configure Jetpack Compose.
- [x] Configure the application theme: dark and light, following the system setting, with a fixed Material 3 palette and no dynamic color (`spec.md` §2.1).
- [x] Keep UI strings in English only, in `res/values/strings.xml`, with no translations (`spec.md` §2.1).
- [x] Default `versionCode = 1` and `versionName = "0.0.0-dev"` for builds without a version tag (`spec.md` §6).
- [x] Establish the initial project package structure: only the packages with files (`MainActivity.kt`, `ui/theme/`); each phase creates the packages it fills (`spec.md` §3.2), since Git does not track empty directories.
- [x] Expand the existing README.md with project information (description, requirements, build and test commands; installation docs in Phase 6).
- [x] Replace `.gitignore` with the Android template: the current one ignores `*.jar` (drops `gradle/wrapper/gradle-wrapper.jar` and breaks CI) and lacks `build/`, `.gradle/`, `local.properties`, `*.jks`, `*.keystore`.

### Dependencies

- [x] Add Kotlin Coroutines and Flow.
- [x] Add OkHttp.
- [x] Add kotlinx.serialization.
- [x] Add Room (runtime only; KSP with `room-compiler` and the Room Gradle plugin are added in Phase 3, with the first entity).
- [x] Add DataStore.
- [x] Add Vico chart library.
- [x] Add test dependencies: JUnit 4 (Robolectric's runner is JUnit 4), `kotlinx-coroutines-test`, Robolectric, OkHttp `MockWebServer` (`spec.md` §3.1).
- [x] Configure dependency version management in `gradle/libs.versions.toml`.

### CI foundation

- [x] Create the GitHub Actions workflow (`.github/workflows/ci.yml`), triggered on pull requests and on pushes to `main`.
- [x] Configure Android build environment with JDK 21 (Temurin, `actions/setup-java` with `distribution: temurin`, `java-version: 21`), matching `.tool-versions` (`spec.md` §3.1).
- [x] Add a Debug build job.
- [x] Add JVM test execution (`./gradlew testDebugUnitTest`: unit tests and Robolectric integration tests; `spec.md` §3.1).
- [x] Validate the initial build (CI green on PR #2).

**Acceptance criteria:**

- The project builds successfully.
- The application launches on an Android emulator.
- The initial CI workflow passes.

---

## Phase 1 — Binance Market Data Integration

**Goal:** Implement reliable access to Binance public market data.

### REST client

- [x] Implement the Binance REST API client (OkHttp + kotlinx.serialization).
- [x] Implement historical kline retrieval.
- [x] Support 5m timeframe.
- [x] Support 15m timeframe.
- [x] Support 1h timeframe.
- [x] Support 1d timeframe.
- [x] Implement API response parsing.
- [x] Implement error handling.
- [x] Implement request cancellation.
- [x] Add unit tests for response parsing.

### WebSocket client

- [x] Implement the Binance WebSocket client as a single process-scoped instance (combined streams).
- [x] Subscribe to `btcusdt@ticker`.
- [x] Subscribe to `btcusdt@kline_<interval>` for the selected timeframe.
- [x] Declare `INTERNET` and `ACCESS_NETWORK_STATE` and block cleartext traffic with a Network Security Configuration (`cleartextTrafficPermitted="false"`; `spec.md` §5).
- [x] Switch the kline subscription on timeframe change (`UNSUBSCRIBE` + `SUBSCRIBE`, same connection). Coalesce every stream set change (timeframe and Home visibility): the first change after a quiet second goes out immediately, then at most once per second, send only the difference to the latest desired set (5 messages per second limit, pings and pongs included); while `Connecting`/`Reconnecting`, send nothing and build the next URL from the latest set, then send the difference after `onOpen` (`spec.md` §3.3), with unit tests.
- [x] Discard kline messages from the previous interval after a timeframe change and cancel the previous REST candle load (`spec.md` §3.3), with unit tests.
- [x] Implement ticker message parsing.
- [x] Implement kline message parsing.
- [x] Give each `SUBSCRIBE`/`UNSUBSCRIBE` request an integer `id` from a counter in the client starting at 1 (`spec.md` §2.2).
- [x] Handle `SUBSCRIBE`/`UNSUBSCRIBE` responses (`{"result", "id"}` and errors `{"code", "msg"}` with an optional `"id"`, not wrapped; `spec.md` §2.2). A failure response is logged and treated as a lost connection, so the reconnection restores the subscriptions, with unit tests.
- [x] Implement connection state tracking.
- [x] Implement connection lifecycle management.
- [x] Implement exponential backoff (first attempt without delay after a connection up for 60 s or after leaving `Idle`; after the n-th consecutive failure, `min(1 s × 2ⁿ⁻¹, 60 s)`, plus 0–20% jitter that only adds (at most 72 s), from an injected random source; the counter resets only after 60 s up, so a connection dropping sooner counts as failed; `spec.md` §2.8), with unit tests.
- [x] Implement network interruption handling.
- [x] Reconnect after 10 seconds without messages while `Connected` (half-open connection watchdog; off while `Connecting`/`Reconnecting`), with unit tests.
- [x] Reset the backoff on `ConnectivityManager` network availability, only in `Connecting` or `Reconnecting` (`onAvailable` fires on registration); a failed attempt after it waits the backoff delay, with unit tests.
- [x] Implement the internal `Idle` state (empty stream set, connection closed on purpose; backoff, watchdog and network callback do nothing; entering it resets the backoff counter; `spec.md` §3.3), with unit tests.
- [x] Normalize parsed prices (not volume or the 24-hour change) with `setScale(2, RoundingMode.UNNECESSARY)`, discard and log a message whose price is finer than the tick size instead of crashing, and compare prices only with `compareTo` (`spec.md` §2.5), with unit tests.
- [x] Derive the stream set from Home visibility and monitoring state (`spec.md` §3.3), with unit tests. Monitoring state exists only from Phase 4: here, test the derivation function and treat monitoring as stopped; Phase 4 wires the real state.
- [x] Implement connection recovery, restoring current subscriptions.
- [x] Handle the Binance 24-hour connection close as a routine reconnection.
- [x] Avoid duplicate subscriptions.
- [x] Add WebSocket parser tests.
- [x] Validate behavior with a real Binance connection.

### Domain models

- [x] Define the Bitcoin ticker model.
- [x] Define the candlestick model.
- [x] Define the market connection state.
- [x] Implement market data repositories as concrete classes (interface only when a test needs a fake).

**Acceptance criteria:**

- The application can retrieve BTCUSDT market data.
- The ticker updates through WebSocket.
- Historical candles load for all supported timeframes.
- Connection interruptions are handled without crashing.

---

## Phase 2 — Main Screen and Chart Interface

**Goal:** Build the primary application experience.

### Main screen

- [x] Implement the main screen using Jetpack Compose.
- [x] Display the current BTCUSDT price.
- [x] Display the 24-hour percentage change with 2 decimal places (`HALF_UP`), sign and arrow, not only color; a value that rounds to zero shows `0.00%` with no sign or arrow (`spec.md` §2.1, §4), with unit tests.
- [x] Display Binance connection status.
- [x] Implement loading states.
- [x] Implement error states, including a retry action when the candle REST load fails (`spec.md` §3.3).
- [x] Implement stale data indication (last ticker message older than 10 seconds, in any connection state; kline messages and control responses do not refresh it), and the `—` placeholder before the first price (`spec.md` §2.1), with unit tests.
- [x] Format prices with the device locale and exactly 2 decimal places.
- [x] Implement navigation from Home to Alerts and History.
- [x] Wire Home visibility (lifecycle `STARTED` and current route) into the stream set derivation (Phase 1): leaving Home with monitoring stopped closes the connection (`spec.md` §3.3).
- [x] Apply the dark and light themes, following the system setting; validate both, including chart and price-change colors.
- [x] Call `enableEdgeToEdge()` and apply system bar insets on Home, Alerts and History (mandatory with `targetSdk` 35+; `spec.md` §4).
- [x] Validate layouts on different screen sizes and at the largest system font size.
- [x] Give icon-only buttons a `contentDescription` (`spec.md` §4). The navigation bar icons have text labels and are decorative; the first icon-only button is the alert menu (Phase 3).
- [x] Apply the visual design (`spec.md` §4 Visual design): fixed palette, JetBrains Mono for numbers, bottom navigation, connection and stale pills, timeframe tabs; validate both themes and font scale 2.0.

### Candlestick chart

- [x] Spike before the chart tasks: check how Vico draws volume bars below the candles sharing the time axis (Vico layers may share one drawing area). Options: two charts with synchronized scroll and zoom, or bars in the chart's bottom band on their own axis. Record the choice in `spec.md` §2.3 (one chart: candles on the start axis, volume on the end axis).
- [x] Integrate Vico.
- [x] Implement candlestick visualization.
- [x] Load historical candles.
- [x] Create the single process-scoped DataStore instance (`spec.md` §3.5); Phase 4 reuses it.
- [x] Implement timeframe selection (default `1h`, persisted in DataStore), with unit tests.
- [x] Implement 5m chart.
- [x] Implement 15m chart.
- [x] Implement 1h chart.
- [x] Implement 1d chart.
- [x] Implement horizontal navigation within the loaded candles (200 from REST plus the appended live ones; `spec.md` §2.3).
- [x] Implement zoom.
- [x] Display selected candle OHLC values.
- [x] Display candle volume as bars below the candles (kline `v`, in BTC with locale formatting and trailing zeros removed; the ticker's 24-hour volume is not used; `spec.md` §2.1), with unit tests for the formatting.
- [x] Implement live candle updates: same `openTime` replaces the last candle, newer appends, older is discarded (`spec.md` §2.3).
- [x] Load candles as subscribe → REST → apply buffered updates (REST starts only once the subscription is in effect: the connection with the stream in its URL is open, or the `SUBSCRIBE` response with the matching `id` has arrived), on start, timeframe change, reconnection and Home becoming visible again, only while Home is visible (`spec.md` §3.3), with unit tests for the merge (buffered and live) and the reload triggers.

**Acceptance criteria:**

- The main screen displays real BTCUSDT market data.
- All four timeframes work.
- Historical and live candle data remain consistent.
- The interface handles loading and network failures correctly.

---

## Phase 3 — Local Persistence and Alert Management

**Goal:** Implement alert creation, management, and persistence.

### Database

- [x] Configure Room: add KSP with `room-compiler` and the Room Gradle plugin (not added in Phase 0).
- [x] Create `PriceAlertEntity` (including `activationCycle`).
- [x] Create `AlertHistoryEntity`.
- [x] Implement alert DAO.
- [x] Implement history DAO (its queries live in `AlertDao`: the trigger transaction writes both tables).
- [x] Enable Room schema export (`exportSchema = true`, `room { schemaDirectory(...) }`) and commit the `schemas/` directory; migrations start after v1.0.0.
- [x] Bump `@Database(version)` on every schema change, including during `v0.*`: without the bump Room crashes on the identity hash check, fallback or not (`spec.md` §3.5). Schema v1; the rule is a comment on `AppDatabase` and in `AGENTS.md`.
- [x] Build the database with `fallbackToDestructiveMigration(dropAllTables = true)` while the version is `v0.*`, so a schema change between pre-releases drops test data instead of crashing (`spec.md` §3.5). Replaced in Phase 7.
- [x] Keep history entries when an alert is deleted (no FK cascade).
- [x] Implement transactional alert triggering (conditional `UPDATE` matching `activationCycle`, history insert only if one row changed; enabling and reactivation increment `activationCycle` in a single `UPDATE`; `spec.md` §3.5).
- [x] Add database tests.

### Alert domain

- [x] Define the `PriceAlert` domain model.
- [x] Define the `AlertDirection` enum.
- [x] Implement ABOVE alert evaluation.
- [x] Implement BELOW alert evaluation.
- [x] Implement price crossing detection.
- [x] Use BigDecimal for all monetary comparisons.
- [x] Implement per-cycle baseline handling keyed by `(id, activationCycle)` on creation, enabling and reactivation; drop the baseline of every cycle that is no longer Active (`spec.md` §2.5).
- [x] Keep `previousPrice` across reconnections within a monitoring session; reset it on monitoring start or service restart.
- [x] Implement alert state transitions (trigger, disable, enable, reactivate; `spec.md` §2.5).
- [x] Implement duplicate trigger prevention (the conditional `UPDATE` in the trigger transaction; the engine adds no second guard).
- [x] Implement alert state persistence.
- [x] Implement alert history creation.
- [x] Add comprehensive alert engine unit tests.

### Alert interface

- [x] Implement the alerts screen.
- [x] Subscribe the ticker while Alerts is visible, for the distance to each target (`spec.md` §3.3), with unit tests.
- [x] Implement alert creation form.
- [x] Implement target price validation (> 0, at most 2 decimal places counted as typed, so `1.000` and `100,000` are rejected; normalized to scale 2 before saving; one decimal separator `.` or `,` with a digit on each side, no grouping separators, surrounding whitespace trimmed; `spec.md` §2.5), with unit tests.
- [x] Show the parsed target formatted with the device locale before saving.
- [x] Implement ABOVE/BELOW direction selection.
- [x] Implement alert activation and deactivation.
- [x] Implement alert deletion, as an action in the alert's menu (no swipe; `spec.md` §4 Visual design).
- [x] Implement alert reactivation.
- [x] Show the distance from the current price to the target (percentage and bar) on each Active alert (`spec.md` §4 Visual design).
- [x] Show the number of Active alerts as a badge on the Alerts navigation item.
- [x] Display active, triggered and disabled alert states: Active and Disabled ordered `createdAt DESC, id DESC`, Triggered `triggeredAt DESC, id DESC` (never `ORDER BY targetPrice`: it is a string; `spec.md` §4), with database and unit tests.
- [ ] Order the Active and Disabled lists by target, highest first, equal targets `createdAt DESC, id DESC`, sorted in Kotlin with `BigDecimal.compareTo` (`spec.md` §4), with unit tests.

### History interface

- [x] Implement alert history screen.
- [x] Display target price.
- [x] Display observed price.
- [x] Display alert direction.
- [x] Display trigger timestamp (device time zone and locale; `spec.md` §2.7).
- [x] Group entries by day in the device time zone (`spec.md` §4 Visual design).
- [x] Sort records by newest first (`ORDER BY triggeredAt DESC, id DESC`, auto-generated `Long` id; `spec.md` §2.7).
- [x] Validate history persistence across a database reopen (integration test).

**Acceptance criteria:**

Alerts are evaluated only while monitoring runs (`spec.md` §2.5), which arrives in Phase 4; here, triggering is verified by tests.

- Users can create and manage alerts.
- Alert evaluation correctly detects price crossings (unit tests).
- Alerts are not triggered repeatedly (unit and database tests).
- Alert configuration survives application restarts.
- The trigger transaction writes the history entry (database tests).

---

## Phase 4 — Background Price Monitoring

**Goal:** Implement continuous price monitoring through an Android Foreground Service.

This is a critical phase because Android background execution restrictions can affect the application's main functionality.

The physical device checks of this phase (vibration without `VIBRATE`, screen-off monitoring, Task Manager, Recents, notification dismissal, reboot, manufacturer restrictions, battery) are deferred to Phase 5 Device testing. The tasks below that depend on them stay open until those checks run.

### Platform investigation

- [x] Review current Android Foreground Service requirements: recorded in `spec.md` §2.8 (`specialUse` from API 34, `ServiceCompat.startForeground` below API 29, the `startForeground` deadline, `dataSync` limited to 6 hours per day on Android 15).
- [x] Declare the `specialUse` Foreground Service type with `PROPERTY_SPECIAL_USE_FGS_SUBTYPE`; start it with `ServiceCompat.startForeground`.
- [x] Declare the remaining permissions listed in `spec.md` §5 (network ones are declared in Phase 1), except `WAKE_LOCK`, declared only if the screen-off test requires it (Battery validation below). `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` is declared (4c); `VIBRATE` is not declared and waits for the device check below.
- [x] Check whether alert vibration works without `VIBRATE`; if it does, remove its row in `spec.md` §5, otherwise declare it. It works on the device: the row is removed and the permission stays undeclared.
- [x] Set `android:allowBackup="false"` and `android:dataExtractionRules` excluding all data from cloud backup and device transfer (`spec.md` §5).
- [x] Review required manifest declarations: the service (`exported="false"`, `specialUse` with its subtype property), the permissions, `allowBackup`, `dataExtractionRules` and `networkSecurityConfig` match `spec.md` §2.8 and §5.
- [x] Review runtime permission requirements: `POST_NOTIFICATIONS` (API 33+) is the only runtime permission, requested on monitoring start and alert creation; below API 33 the Home warning relies on `areNotificationsEnabled()`. The others are normal permissions; the battery exemption is a system dialog.
- [x] Validate behavior on the `minSdk` and `targetSdk` versions. The service Robolectric tests run on API 26 and 37; checked on an API 26 emulator, an API 37 emulator and an API 36 device. Results in `spec.md` §7 (Device test results).
- [ ] Document manufacturer-specific battery restrictions.
- [x] Validate service startup restrictions: monitoring starts only from a user action in the foreground (a refused start is caught on Home); the only background start is the `START_STICKY` restart, whose refusal ends as Interrupted, with Robolectric tests.

### Service implementation

- [x] Implement `PriceMonitorService`, in the main process (no `android:process`; `spec.md` §2.8).
- [x] Implement explicit monitoring start action.
- [x] Implement monitoring stop action.
- [x] Integrate the Binance WebSocket client.
- [x] Integrate the alert engine.
- [x] Implement service lifecycle management.
- [x] Implement persistent notification.
- [x] Persist the `monitoringRequested` flag in DataStore, through the single process-scoped DataStore instance created in Phase 2 and shared with the UI (`spec.md` §3.5).
- [x] Expose "the service is running" as a process-scoped in-memory `StateFlow`: `true` from the start action once `startForegroundService` returns and from `onCreate`, `false` in `onDestroy` (`spec.md` §2.8).
- [x] Derive and expose the monitoring state (Stopped, Running, Interrupted; `spec.md` §2.8), with unit tests.
- [x] Return `START_STICKY`; handle a refused restart as Interrupted; call `ServiceCompat.startForeground` first in every `onStartCommand`, before any suspending work; on a restart with a `null` intent, then `stopSelf()` if `monitoringRequested` is `false` (`spec.md` §2.8), with Robolectric tests calling `onStartCommand(null, 0, 1)` directly for both values (`spec.md` §7).
- [x] Start: `startForegroundService`, then set the running flag, then write `monitoringRequested = true`; stop: write `false` before stopping the service, so a normal start or stop never shows Interrupted (`spec.md` §2.8), with unit tests.
- [x] Display monitoring status and the monitoring control on the main screen: `Start` while Stopped, `Stop` while Running, both while Interrupted (`spec.md` §2.1), with unit tests.
- [x] Warn on the main screen when Active alerts exist and monitoring is Stopped or Interrupted, with unit tests (`spec.md` §7).
- [x] Offer the battery optimization exemption dialog on user action, from Home next to the monitoring control; hide the action once `isIgnoringBatteryOptimizations()` is `true`, re-evaluated on Home `ON_RESUME` (`spec.md` §2.1, §4), with unit tests.
- [x] Evaluate alerts only while monitoring is running.
- [x] Implement connection status exposure: the connection state and the monitoring state are process-scoped `StateFlow`s shared by the service and the UI; Home shows them in the connection and stale pills and the monitoring row. The monitoring notification does not show the connection (`spec.md` §2.8).
- [x] Implement service cleanup.
- [x] Make `onStartCommand` idempotent: a repeated start must not open a second connection or evaluation loop (Android already keeps a single service instance).
- [x] Wire the real monitoring state into the stream set derivation (Phase 1).
- [x] Ensure database operations are safe during service execution: a `SQLiteException` stops the service (Interrupted) instead of crashing the process (`spec.md` §2.8), with a Robolectric test. The Alerts screen actions are reviewed in Phase 5 (Review error handling).

### Notification implementation

- [x] Create the monitoring notification channel (low importance).
- [x] Create the price alerts notification channel (high importance).
- [x] Display monitoring status (do not update the notification on every ticker message).
- [x] Add an action to stop monitoring.
- [x] Open the History screen when an alert notification is tapped.
- [x] Open Home when the monitoring notification is tapped (`spec.md` §2.8).
- [x] Implement price alert notifications, posted only after the trigger transaction commits, each tagged with its history entry id and a fixed alert ID (`notify(historyId.toString(), ALERT_NOTIFICATION_ID, …)`; `spec.md` §2.6), with unit tests.
- [x] Configure default notification sound.
- [x] Configure vibration.
- [x] Request notification permission, while not granted, on every monitoring start and alert creation, without blocking the action on the dialog result (`spec.md` §2.6).
- [x] Warn on the main screen when Active alerts exist and notifications are disabled: permission denied, app notifications off (`areNotificationsEnabled()`) or Price alerts channel blocked; the warning opens the matching system settings and is re-evaluated on Home `ON_RESUME` (`spec.md` §2.1), with unit tests (`spec.md` §7).
- [x] Verify behavior when the user dismisses the monitoring notification (Android 14+): the service keeps running. Results in `spec.md` §7 (Device test results).

### Lifecycle and recovery

- [x] Handle network disconnection: the shared Binance client reconnects with backoff (Phase 1); the monitoring loop and its baseline survive the lost connection, so a crossing across the reconnection notifies, with a Robolectric test.
- [x] Handle network reconnection: backoff reset on network availability and the half-open watchdog (Phase 1).
- [x] Handle WebSocket failure: a failure or a failed subscription response is a lost connection (Phase 1).
- [x] Handle service interruption: `START_STICKY` restart, refused restart and a database failure end as Interrupted, with Robolectric tests.
- [x] Handle application process termination: the in-memory running flag resets, so the state is Interrupted; the restart checks `monitoringRequested`, with Robolectric tests. The device check is in Phase 5 Device testing.
- [x] Verify monitoring is not restarted after device reboot and the UI shows it as Interrupted. Results in `spec.md` §7 (Device test results).
- [x] Ensure users are informed when monitoring is inactive.
- [x] Validate behavior when the application is swiped away: the service keeps running. Results in `spec.md` §7 (Device test results).

### Battery validation

- [ ] Measure idle battery consumption with monitoring disabled.
- [ ] Measure battery consumption with monitoring enabled.
- [ ] Test with the screen turned off; if ticker updates are missed, add a `PARTIAL_WAKE_LOCK` while monitoring (declaring `WAKE_LOCK`) and measure its cost (`spec.md` §2.8, §5).
- [ ] Test extended monitoring sessions.
- [x] Review network activity: in the background the single connection carries only `btcusdt@ticker` (about one message per second, answered pings aside); other traffic comes only from reconnections (watchdog and backoff). The radio cost is inherent to real-time monitoring. `@miniTicker` was considered and kept out: same frequency, no `P` field; revisit only if the Phase 5 overnight measurement shows a high cost.
- [x] Optimize unnecessary processing and database writes: nothing to optimize. Each message costs one JSON parse, a `Ticker` and an `AlertEngine` pass over the in-memory alert list; the database is written only by a trigger transaction, DataStore only on start and stop, and the monitoring notification only when the Active count changes. The Phase 5 measurement can reopen it.
- [ ] Document measured results.

**Acceptance criteria:**

- Monitoring works with the application in the background.
- Monitoring works with the screen turned off under supported conditions.
- The persistent notification is displayed correctly.
- Alerts are evaluated while monitoring is active.
- A real price crossing posts a notification and appears in History, and the entry survives an application restart.
- Connection failures are handled gracefully.
- Battery consumption is measured and documented.

---

## Phase 5 — Application Hardening and Testing

**Goal:** Validate application reliability, correctness, and usability.

### Unit testing

Unit tests are written with each feature, in the phase that implements it.

- [x] Verify every unit test listed in `spec.md` §7 exists and passes; add the missing ones. Added: price placeholder, watchdog while `Reconnecting`, klines and control responses not refreshing the stale count. The `versionCode` derivation tests ship with that logic in Phase 6 GitHub Actions.

### Integration testing

- [x] Test Room persistence. `AlertRepositoryTest` (Robolectric), including a database reopen.
- [x] Test database transactions. `AlertRepositoryTest` (duplicate trigger, replaced cycle) and the database failure test in `PriceMonitorServiceTest`.
- [x] Test repository behavior. `AlertRepositoryTest`, `CandleRepositoryTest`, `SettingsRepositoryTest`.
- [x] Test WebSocket reconnection. `BinanceStreamClientTest` (fake connector), `OkHttpWebSocketConnectorTest` (`MockWebServer`) and the lost connection test in `PriceMonitorServiceTest`.
- [x] Test historical candle recovery. `CandleRepositoryTest` (reload on a new `InEffect`, failed load and retry) and the `InEffect` tests in `BinanceStreamClientTest`.
- [x] Test notification generation. `NotificationsTest` and the alert notification tests in `PriceMonitorServiceTest`.
- [x] Test service and alert engine integration. `PriceMonitorServiceTest`.

### Device testing

These include the Phase 4 device checks; record the results in `spec.md` and close the matching Phase 4 tasks.

- [x] Test on a physical Android device: Samsung Galaxy A54, Android 16 (API 36), One UI 8.5. Results in `spec.md` §7 (Device test results).
- [x] Test on different Android versions: API 36 on the device, API 26 and API 37 on emulators.
- [x] Test alert vibration without the `VIBRATE` permission, with the device in vibrate mode.
- [ ] Test screen-off monitoring, unplugged, for 60 minutes, without and then with the battery optimization exemption; measure the alert delay against the `1m` candle that crossed the target.
- [ ] Document the manufacturer battery restrictions found (default app battery setting, sleeping apps) and what the exemption changes.
- [x] Test swiping the app away from Recents while monitoring runs.
- [x] Test dismissing the monitoring notification (Android 14+).
- [ ] Measure battery consumption overnight, with monitoring stopped and with monitoring running.
- [x] Test Wi-Fi disconnection.
- [x] Test mobile data transitions.
- [x] Test airplane mode transitions.
- [x] Test notification permission denial, app notifications off and Price alerts channel blocked.
- [x] Test application process termination: `START_STICKY` did not restart the service within 6 minutes; Home shows Interrupted.
- [x] Test stopping the app from the Task Manager (Android 13+); record whether `START_STICKY` restarts it: it does not.
- [x] Test device reboot behavior.
- [ ] Test long-running monitoring sessions.

### Application quality

- [x] Review error handling. Writes started by user actions log a database or DataStore failure instead of crashing (`launchUserWrite`, `spec.md` §2.5); the service already stops on a database failure (§2.8).
- [x] Review logging. Only `Log.w`, for discarded messages, lost connections and refused or failed operations; no user data (targets, ids) is logged.
- [x] Review permission declarations. The merged manifest has the six permissions of `spec.md` §5, plus `androidx.core`'s app-internal `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.
- [x] Review network security configuration. `cleartextTrafficPermitted="false"` in the base config, no `usesCleartextTraffic`.
- [x] Remove unused dependencies. Removed `ui-tooling` and `ui-tooling-preview` (no `@Preview` in the code).
- [x] Remove debug-only code from Release builds. None: `app/src/debug` holds only the debug app name.
- [x] Verify no unnecessary personal data is collected. No accounts, analytics or backend; the only network traffic is the Binance public market data.
- [x] Verify alert data is not included in Android backups or device-to-device transfer (`allowBackup="false"`, `dataExtractionRules`). Both set; the rules exclude every domain from cloud backup and device transfer. The on-device check is in `spec.md` §8 (Phase 7).
- [x] Keep a Triggered alert's target on one line. With the Reactivate button trailing, the target wrapped (`65.760,` / `00`) on the Galaxy A54; the button now sits below the observed price, and the target stays on one line.

### Chart alert lines

Chart overlays from `docs/prototypes/chart-options.html`, option 2 (`spec.md` §2.3).

- [x] Draw the last price line with its tag, in the last candle's color.
- [x] Draw the crosshair on the selected candle, with the close and time tags.
- [x] Color each volume bar by its candle's direction.
- [x] Show the selected candle's own change next to its time, above the OHLC line.
- [x] Draw each Active alert as a line labeled with its target and distance from the price; pin alerts outside the candles' range to the edge.
- [x] Create an alert by long-pressing the chart: the New alert sheet opens with the touched price and the matching direction. Checked on the API 37 emulator: `Above 73452` over the price, `Below 66642` under it, and the created alert's line drawn.
- [x] Check the overlays on the device, in light and dark themes. Results in `spec.md` §7 (Device test results).
- [x] Fit the price axis and the volume scale to the visible candles, refit when a candle enters or leaves the screen; the last price is pinned to the edge when scrolled out of range. Checked on the Galaxy A54: 1h and 15m candles fill the chart height at the end and after scrolling back, with `66.162 ↓` pinned to the bottom.
- [x] Keep alert labels from overlapping: a target near the bottom is labeled under a Below alert pinned to that edge. Labels stack in price order; checked on the API 37 emulator with `70,000`/`69,800` and two alerts pinned to the bottom.

**Acceptance criteria:**

- Critical business rules are covered by automated tests.
- No critical application crashes remain.
- Network failures do not corrupt alert state.
- The application behaves predictably under tested lifecycle conditions.

---

## Phase 6 — Release Automation

**Goal:** Automate signed APK generation and GitHub Releases publication.

### Signing configuration

- [x] Generate the release signing key outside the repository, then back up the `.jks` and its passwords in a password manager (losing it blocks every future update):

  ```bash
  mkdir -p ~/keys
  keytool -genkeypair -v -keystore ~/keys/bitcoin-alert-release.jks -alias bitcoin-alert -keyalg RSA -keysize 4096 -validity 10000
  keytool -list -v -keystore ~/keys/bitcoin-alert-release.jks -alias bitcoin-alert | grep SHA256
  ```

- [x] Create the developer account (`spec.md` §6): verify identity with a government-issued photo ID, a proof of address, and an email and phone number (2-Step Verification is already on). Done in the Play Console instead of the Android Developer Console; identity verified on 2026-11-23.
- [x] Register `io.github.allisson.bitcoinalert` with the SHA-256 fingerprint; wait for *Registered*. Done before the `v1.0.0` tag (`v0.*` pre-releases may ship first), so GitHub Releases installs keep working after the 2027 global rollout. Registered on 2026-11-25 on the Play Console Android developer verification page, key *Verified*.
- [x] Record the outcome (application ID and signing certificate fingerprint registered) and the installation path in `spec.md` §6.
- [x] Configure signing credentials as GitHub Actions Secrets: `KEYSTORE_BASE64` (output of `base64 -i ~/keys/bitcoin-alert-release.jks`), `KEYSTORE_PASSWORD` and `KEY_ALIAS`. The PKCS12 keystore `keytool` generates uses the same password for the store and the key, so Gradle passes `KEYSTORE_PASSWORD` as both `storePassword` and `keyPassword`.
- [x] Configure Release signing: Gradle reads `KEYSTORE_FILE`, `KEYSTORE_PASSWORD` and `KEY_ALIAS` from the environment, and the Release APK is unsigned without them. Checked with a throwaway key: `apksigner verify` printed its certificate.
- [x] Verify signing: download the `v0.1.0` APK and check that `apksigner verify --print-certs` prints the key's fingerprint (signing happens only in CI; the password never sits on the local machine). It printed `fcdfa238…a670`, the fingerprint `keytool` showed.
- [x] Document secure backup of the signing key (README, Release process).
- [x] Verify that subsequent releases use the same signing identity: `v0.1.1` installed over `v0.1.0` on the Galaxy A54 as an update.

### GitHub Actions

- [x] Create the release workflow, with `permissions: contents: write` so the `GITHUB_TOKEN` can create the release.
- [x] Trigger builds from version tags.
- [x] Keep R8 minification and resource shrinking disabled for Release (`spec.md` §6).
- [x] Derive `versionCode` and `versionName` from the tag in one Gradle build logic function; fail on tags outside `vMAJOR.MINOR.PATCH` with MINOR/PATCH ≤ 99, on leading zeros and on `v0.0.0` (`spec.md` §6), with unit tests (`buildSrc`, run in CI with `./gradlew -p buildSrc test`).
- [x] Configure Android build environment.
- [x] Run unit tests before building.
- [x] Build the Release APK and name it `bitcoin-alert-vX.Y.Z.apk` (Gradle outputs `app-release.apk`; the checksum file and the release asset use the final name; `spec.md` §6).
- [x] Sign the APK.
- [x] Generate the SHA-256 checksum in `sha256sum` format (`spec.md` §6).
- [x] Create GitHub Release (`v0.*` tags as pre-releases; `spec.md` §6).
- [x] Attach APK to the release.
- [x] Attach checksum to the release.
- [x] Validate the complete release workflow with `v0.x.y` tags only: every tag consumes a `versionCode`, so never use a `v1.x` tag for testing. `v0.1.0` and `v0.1.1` published as pre-releases with the APK and checksum; `sha256sum -c` passes.
- [x] Validate application startup performance on the device with the Release APK: 296 to 364 ms cold start on the Galaxy A54 (`spec.md` §7, Device test results).
- [x] Measure chart rendering performance on the device with the Release APK: 11.64% janky frames while scrolling, 19 ms median frame time on a 60 Hz display (`spec.md` §7, Device test results).
- [x] Decide whether chart scrolling needs profiling: compare scrolling with the axis refit on and off; profile only if turning it off helps. It does: 5.32% to 6.49% janky frames with the refit, 2.92% to 3.53% without (`spec.md` §7, Device test results). The single manual measurement above (19 ms median) was noise; scripted rounds give 15 ms.
- [x] Profile the axis refit while scrolling with a Perfetto trace, and cut its cost if the trace shows a fix in our code. The trace showed a refit almost every frame, each laying out the axis labels again; the refit now runs only when the fit changes, at most every 150 ms: 4.51% to 5.25% janky frames against 6.57% to 9.13%, measured back to back (`spec.md` §2.3, §7).

### Documentation

- [x] Create the adaptive launcher icon: a white bell with the bitcoin sign cut out, on the theme's orange, with the same foreground as the themed (monochrome) icon. Checked on the Galaxy A54 (One UI squircle mask).
- [x] Write installation instructions.
- [x] Document application permissions.
- [x] Document monitoring behavior.
- [x] Document notification configuration.
- [x] Document known Android limitations.
- [x] Document the release process.
- [x] Publish the signing certificate SHA-256 fingerprint in the README (`spec.md` §6).
- [x] Document how to build locally.

**Acceptance criteria:**

- A version tag triggers the release workflow.
- The workflow generates a signed APK.
- The APK is published as a GitHub Release asset.
- The SHA-256 checksum is available.
- The APK can update an existing installation signed with the same key.

---

## Phase 7 — MVP Final Validation

**Goal:** Validate the complete application before declaring version 1.0.0 stable.

### Final checklist

- [ ] Every MVP acceptance criterion in `spec.md` §8 is checked (that list is the single source; do not copy it here). The `v0.1.2` walkthrough checked all but screen-off monitoring, which waits for the screen-off tests (`spec.md` §7, MVP walkthrough); accessibility was checked after the wrap fix below.
- [x] Check on the device that alert data is excluded from cloud backup and device-to-device transfer: `bmgr` with the local transport refused the cloud backup, sent an empty device transfer, and restored nothing after `pm clear` (`spec.md` §7, MVP walkthrough).
- [x] Keep an Active alert's target on one line at font scale 2.0 (Disabled rows share the layout): it wrapped (`65.171,` / `00`) next to the switch on the Galaxy A54. The direction and the target now flow: when both do not fit, the whole target moves below the direction. Checked on the Galaxy A54 at font scale 2.0 (Active and Disabled rows) and 1.15 (unchanged) (`spec.md` §4 Accessibility).
- [ ] Battery consumption is documented.
- [ ] Application documentation is complete.

### Release

Phase 8 (Alarm delivery) is done before this section: its schema change ships under the `v0.*` destructive fallback, with no migration.

- [ ] Replace `fallbackToDestructiveMigration(dropAllTables = true)` with `fallbackToDestructiveMigrationFrom(dropAllTables = true, <every schema version older than v1.0.0's>)` and freeze the v1 schema; from now on every schema change ships a Room migration (`spec.md` §3.5). Verify that updating the last `v0.*` install to `v1.0.0` opens without a crash.
- [ ] Prepare version `v1.0.0`.
- [ ] Create Git tag.
- [ ] Publish GitHub Release.
- [ ] Verify APK download.
- [ ] Verify APK installation.
- [ ] Verify application update behavior.

**Final acceptance criteria:**

The Bitcoin Alert MVP is considered complete when all critical requirements in `spec.md` have been implemented, tested, and verified on a physical Android device.

---

## Phase 8 — Alarm Delivery

**Goal:** Let an alert wake the user: an alert with the Alarm delivery rings over the lock screen until dismissed (`spec.md` §2.6, Alarm delivery).

Done before the Phase 7 Release section, so the schema change needs no migration (`spec.md` §3.5). The feature only works if monitoring survives a night with the screen off, so the Phase 4 screen-off test (Battery validation) is part of this phase's acceptance.

### Domain and persistence

- [x] Add the delivery (`NOTIFICATION`, `ALARM`) to `PriceAlert` and `AlertHistoryEntry`; add the `delivery` column to `price_alerts` and `alert_history`, copied into the history entry by the trigger transaction; bump `@Database(version)` to 2 and commit the exported schema (`spec.md` §2.5, §2.7, §3.5), with Room tests.

### Alarm

- [x] Create the Alarms channel (high importance, no channel sound or vibration) (`spec.md` §2.6).
- [x] Declare `USE_FULL_SCREEN_INTENT` and `VIBRATE` (`spec.md` §5).
- [x] Ring from the service: the default alarm sound in a loop with `USAGE_ALARM`, a looping vibration, audio focus with delayed gain (vibration only during a call); one sound for every ringing alarm. On the device the sound and vibration ring through silent mode and Do Not Disturb, and a trigger during a call only vibrates.
- [x] Post Alarm-delivery notifications on the Alarms channel: ongoing, `CATEGORY_ALARM`, `Dismiss` action, full-screen intent; same tag and ID as other alert notifications.
- [x] Implement `AlarmActivity` (`showWhenLocked`, `turnScreenOn`): title and text in large type, the number of ringing alarms, a large `Dismiss`; opened from the application too while an alarm rings.
- [x] Dismiss, from the screen or the notification, silences every ringing alarm and reposts their notifications as regular.
- [x] Timeout: 10 minutes after the latest trigger, stop ringing and repost the notifications as `Missed`, with an injected clock.
- [x] Stopping monitoring silences a ringing alarm.
- [x] Unit tests for the Alarm delivery listed in `spec.md` §7.

### Interface

- [x] Add the `Alarm` switch to the New alert sheet, off by default, also when opened from the chart (`spec.md` §4).
- [x] Show the alarm clock icon on Alarm-delivery alerts in Alerts and on their History entries (`spec.md` §4).
- [x] Home warnings: the full-screen intent warning, and the blocked Alarms channel in the notifications warning, each only with an Active Alarm-delivery alert, re-evaluated on `ON_RESUME` (`spec.md` §2.1, §4), with unit tests.

### Device testing

- [x] Run the Alarm delivery device tests in `spec.md` §7 on the Galaxy A54 and record the results in `spec.md` §7 (Device test results), including the night with the screen off (Phase 4, Battery validation).

**Acceptance criteria:**

- An Alarm-delivery alert created from the New alert sheet triggers on a real crossing with the device locked, in silent mode and with Do Not Disturb on: the screen turns on and the alarm rings until Dismiss, or for 10 minutes.
- Monitoring with the screen off catches the crossing after a night.
- Notification-delivery alerts behave as before.
- The two Alarm delivery criteria in `spec.md` §8 are checked.

---

## Future Roadmap — Post-MVP

These items are intentionally excluded from version 1.0.0.

They can be prioritized after the MVP is stable.

The candidate list lives in `spec.md` §9.

---

## Progress Tracking

Update this document as implementation progresses.

Rules:

1. Only mark a task complete after implementation and verification.
2. Keep incomplete tasks visible.
3. Add newly discovered tasks to the appropriate phase.
4. Document important architectural decisions.
5. Do not silently remove requirements.
6. Update acceptance criteria when implementation details change.

**End of Roadmap**
