<div align="center">

<img src="docs/banner.png" alt="WithdrawWise: every ATM in Ljubljana, coloured by what it costs with your card" width="100%" />

# WithdrawWise

**Withdraw smarter. Keep your fees.**

An Android app that shows what every ATM in Ljubljana costs with *your* card, takes you to the nearest free one,
logs your withdrawals in two taps and tells you how much you could have saved.

![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Min SDK](https://img.shields.io/badge/minSdk-31-3DDC84?logo=android&logoColor=white)
[![CI](https://github.com/itslanmi/withdrawwise-android-app/actions/workflows/ci.yml/badge.svg)](https://github.com/itslanmi/withdrawwise-android-app/actions/workflows/ci.yml)

[Features](#features) · [How fees work](#how-fees-work) · [Tech](#tech-stack) · [Getting started](#getting-started) · [Docs](#documentation)

</div>

---

## The problem

Taking cash out of the "wrong" ATM can cost a few euros each time. Whether an ATM is free depends on your
card's bank, its partner banks and whether the operator adds a surcharge, and none of that shows on a map.
WithdrawWise works it out for every ATM and colours the map accordingly.

## Features

### 🗺️ A map coloured by your fees

<table>
  <tr>
    <td width="25%"><img src="docs/screenshots/map.png" alt="Map with colour-coded ATM pins" /></td>
    <td width="25%"><img src="docs/screenshots/atm-detail.png" alt="ATM detail sheet with fee breakdown and savings tip" /></td>
    <td width="25%"><img src="docs/screenshots/map-search.png" alt="Accent-insensitive search" /></td>
    <td width="25%"><img src="docs/screenshots/nearest-free.png" alt="Nearest free ATM" /></td>
  </tr>
  <tr>
    <td>Every pin shows <b>your</b> cost: 🟢 free, 🟠 up to 1,50 €, 🔴 more.</td>
    <td>Tap a pin to see the exact fee, <i>why</i> you pay it, and a free ATM nearby.</td>
    <td>Search ignores accents: <code>presern</code> finds <i>Prešernov trg</i>.</td>
    <td><b>Nearest free</b> opens the closest ATM that costs you nothing.</td>
  </tr>
</table>

### 🧾 Log withdrawals and see your history

<table>
  <tr>
    <td width="25%"><img src="docs/screenshots/log-picker.png" alt="ATM picker sorted by fee" /></td>
    <td width="25%"><img src="docs/screenshots/log-sheet.png" alt="Log a withdrawal with live fee preview" /></td>
    <td width="25%"><img src="docs/screenshots/history.png" alt="History grouped by month" /></td>
    <td width="25%"><img src="docs/screenshots/history-undo.png" alt="Swipe to delete with undo" /></td>
  </tr>
  <tr>
    <td>Pick the ATM. The cheapest ones for your card are listed first.</td>
    <td>Quick amounts and a live fee preview before you save.</td>
    <td>Grouped by month, with what you withdrew and paid in fees.</td>
    <td>Swipe to delete, with undo. Tap a row to edit it.</td>
  </tr>
</table>

### 📊 Insights

<table>
  <tr>
    <td width="25%"><img src="docs/screenshots/insights.png" alt="Insights: fees this month compared with last month" /></td>
    <td width="25%"><img src="docs/screenshots/insights-trends.png" alt="Trend chart, avoidable fees and top ATMs" /></td>
    <td width="25%"><img src="docs/screenshots/notification.png" alt="Monthly summary notification" /></td>
    <td width="25%"><img src="docs/screenshots/insights-dark.png" alt="Insights in dark mode" /></td>
  </tr>
  <tr>
    <td>Fees for the week, month or year, compared with the period before.</td>
    <td><b>Avoidable fees</b>: what you paid when a free ATM was within 500 m.</td>
    <td>Weekly and monthly summary notifications that open Insights.</td>
    <td>Light and dark themes designed together.</td>
  </tr>
</table>

### ✨ Also included

- **Onboarding** in three steps: pick your bank, set your name and grant permissions.
- **Light, dark or system theme**, with dark map tiles that match.
- **English and Slovenian**, chosen per app (Android 13+), with correct Slovenian plurals.
- **Adaptive themed launcher icon**, splash screen and predictive back gesture.
- **Works without a Maps key.** Search, details, history and insights all run on bundled data.

👉 The full tour, with every screen, is in [**docs/FEATURES.md**](docs/FEATURES.md).

> **Demo data.** Banks, fees and ATM locations are *illustrative* and bundled as JSON in
> [`app/src/main/assets/seed`](app/src/main/assets/seed). They are not any bank's real price list.

## How fees work

```
fee = issuer fee (your bank, waived at its own and partner ATMs)
    + operator surcharge (e.g. Euronet's 2,95 € for foreign cards)
```

| Your card | ATM | You pay | Why |
|---|---|---|---|
| OTP | OTP Kongresni trg | **Free** | Your own bank |
| Sparkasse | Addiko | **Free** | Partner network |
| OTP | NLB Nama | **1,20 €** | OTP's fee for other banks' ATMs |
| OTP | Euronet Prešernov trg | **4,15 €** | 1,20 € OTP fee + 2,95 € Euronet surcharge |

The fee engine is plain Kotlin with full unit tests. [**docs/FEE_MODEL.md**](docs/FEE_MODEL.md) covers the rules,
rounding, tiers and the "avoidable fee" calculation.

## Tech stack

| Area | Choice |
|---|---|
| Language | Kotlin 2.4 (100 %) |
| UI | Jetpack Compose, Material 3, a custom design system, Poppins font, Material Symbols icons |
| Navigation | Navigation Compose with type-safe `@Serializable` routes |
| Maps and location | Google Maps Compose, custom JSON map styles, Fused Location Provider |
| State | `ViewModel` + Kotlin Coroutines + `StateFlow` (unidirectional data flow) |
| Dependency injection | Hilt (KSP) |
| Storage | Room (withdrawals), DataStore (profile), kotlinx.serialization (seed JSON) |
| Background work | WorkManager with Hilt workers |
| Quality | JUnit, Spotless + ktlint with Compose rules, Android Lint, GitHub Actions |
| Build | Gradle 9, AGP 9, R8 minification for release |

The app is split into two Gradle modules:

```
:domain   pure Kotlin, no Android: money, fee rules, fee engine, insights maths, use cases (unit tested)
:app      Android: Compose screens, ViewModels, Room, DataStore, Maps, WorkManager, Hilt wiring
```

Architecture, data flow and the reasons behind each choice are in [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md).

## Getting started

**You need** Android Studio (latest stable) or JDK 17+ with the Android SDK (platform 37).

```bash
git clone https://github.com/itslanmi/withdrawwise-android-app.git
cd withdrawwise-android-app
# Optional: add MAPS_API_KEY=... to local.properties (see local.properties.example)
./gradlew installDebug   # builds and installs on a running emulator or device
```

In the app, **History → Load sample data** fills every screen with realistic data.

| Command | What it does |
|---|---|
| `./gradlew test` | Unit tests for `:domain` and `:app` |
| `./gradlew spotlessApply` | Formats Kotlin with ktlint |
| `./gradlew lintDebug` | Android Lint |
| `./gradlew assembleRelease` | Minified release APK |

Setting up the Maps key, using the emulator, signing and releases: [**docs/DEVELOPMENT.md**](docs/DEVELOPMENT.md).

## Documentation

| Doc | What's inside |
|---|---|
| [FEATURES.md](docs/FEATURES.md) | Screen-by-screen tour with screenshots |
| [FEE_MODEL.md](docs/FEE_MODEL.md) | Fee rules, worked examples, seed data format, adding ATMs |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Modules, layers, data flow, persistence, background work, testing |
| [DESIGN.md](docs/DESIGN.md) | Design system: colours, type, components, dark mode, localisation |
| [DEVELOPMENT.md](docs/DEVELOPMENT.md) | Setup, Maps key, emulator, CI, releases and signing, troubleshooting |

## Roadmap

- Live ATM data from OpenStreetMap and more Slovenian cities
- Real fee tables per bank
- Home-screen widget with this month's fees
- CSV export
- Compose UI and screenshot tests

## Credits

Built by **Milan Momcilovic**. It started as a faculty project at FERI, University of Maribor, and was
rebuilt as a modern Compose app.

- Font: [Poppins](https://fonts.google.com/specimen/Poppins) (SIL Open Font License 1.1)
- Icons: [Material Symbols Rounded](https://fonts.google.com/icons) (Apache License 2.0)
- Design inspiration: the map-first layout of Ljubljana's Urbana app
