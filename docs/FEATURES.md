# Feature tour

A screen-by-screen walk through WithdrawWise. The screenshots come from a Pixel-sized emulator on Android 15,
with the user's card set to **OTP banka** and **History → Load sample data** used to fill the app.

- [1. Onboarding](#1-onboarding)
- [2. Map](#2-map)
- [3. ATM details](#3-atm-details)
- [4. Logging a withdrawal](#4-logging-a-withdrawal)
- [5. History](#5-history)
- [6. Insights](#6-insights)
- [7. Summary notifications](#7-summary-notifications)
- [8. Profile and settings](#8-profile-and-settings)
- [9. Dark mode](#9-dark-mode)
- [10. Slovenian](#10-slovenian)

---

## 1. Onboarding

<table>
  <tr>
    <td width="33%"><img src="screenshots/onboarding-welcome.png" alt="Welcome" /></td>
    <td width="33%"><img src="screenshots/onboarding-bank.png" alt="Pick your bank" /></td>
    <td width="33%"><img src="screenshots/onboarding-permissions.png" alt="Name and permissions" /></td>
  </tr>
  <tr>
    <td><b>Welcome.</b> One sentence on what the app does.</td>
    <td><b>Pick your bank.</b> Each bank shows how many Ljubljana ATMs are free with its card, so the choice
    has an immediate payoff.</td>
    <td><b>Almost there.</b> An optional first name, plus location and notification permissions. Each is
    requested only when you tap <i>Allow</i>, and both can be skipped.</td>
  </tr>
</table>

**Behind the scenes**
- Onboarding only shows while `UserPreferences.onboardingComplete` is false. That flag lives in DataStore, so
  onboarding never comes back after you finish it, unless you use *Reset app*.
- The system splash screen stays up until the first screen is decided, so you don't see onboarding flash
  before the map.
- The app works without either permission. Without location you still get the map, search and fees, just no
  distances or *Nearest free*.

## 2. Map

<table>
  <tr>
    <td width="33%"><img src="screenshots/map.png" alt="Map" /></td>
    <td width="33%"><img src="screenshots/map-filter-free.png" alt="Free for me filter" /></td>
    <td width="33%"><img src="screenshots/map-search.png" alt="Search" /></td>
  </tr>
  <tr>
    <td><b>Colour-coded pins.</b> Green means free with your card, amber up to 1,50 €, red more than that. The
    blue dot is you.</td>
    <td><b>Filters.</b> <i>Free for me</i>, <i>Low fee</i> and <i>24/7</i> narrow the pins. <i>All</i> brings
    every pin back.</td>
    <td><b>Search.</b> Matches ATM name, bank, address and area. Case and accents are ignored
    (<code>presern</code> → <i>Prešernov trg</i>). Results show your fee and distance.</td>
  </tr>
</table>

- **Fees this month** (bottom left) is a live total of the fees you've logged this month.
- **My location** recentres the camera on you. **Nearest free** is covered in the next section.
- The map uses custom light and dark JSON styles (`res/raw/map_style_*.json`) that hide points of interest, so
  the ATM pins stand out.
- Without a Maps API key the app shows a notice in place of tiles. Pins, search and details keep working
  because the ATM data is bundled. See [DEVELOPMENT.md](DEVELOPMENT.md#google-maps-api-key).

## 3. ATM details

<table>
  <tr>
    <td width="50%"><img src="screenshots/atm-detail.png" alt="Paid ATM with savings tip" /></td>
    <td width="50%"><img src="screenshots/nearest-free.png" alt="Nearest free ATM" /></td>
  </tr>
  <tr>
    <td><b>A paid ATM.</b> The fee for a typical 50 € withdrawal, with the reason in plain words: <i>"OTP fee
    plus a 2,95 € operator surcharge."</i> Chips show the distance, opening hours and contactless support.
    The green tip offers a free ATM nearby, and <i>Show</i> jumps to it.</td>
    <td><b>Nearest free.</b> The map button selects the closest ATM that is free for your card and opens its
    sheet. From there you can open walking directions in Google Maps (the round button) or log a
    withdrawal.</td>
  </tr>
</table>

There are four possible fee explanations:

| Case | Text |
|---|---|
| Own bank | *Your own OTP ATM, no fee.* |
| Partner network | *Partner network, no fee with your Sparkasse card.* |
| Other bank | *Charged by OTP for using another bank's ATM.* |
| Independent operator | *OTP fee plus a 2,95 € operator surcharge.* |

The rules behind them are in [FEE_MODEL.md](FEE_MODEL.md).

## 4. Logging a withdrawal

<table>
  <tr>
    <td width="50%"><img src="screenshots/log-picker.png" alt="ATM picker" /></td>
    <td width="50%"><img src="screenshots/log-sheet.png" alt="Log sheet" /></td>
  </tr>
  <tr>
    <td><b>Where did you withdraw?</b> When you log from History, you first pick the ATM. Free ATMs for your
    card are listed first, and search works the same as on the map. Logging from the map skips this step.</td>
    <td><b>How much?</b> Quick amounts (20 / 50 / 100 / 200 €), the fee for that amount and the total that
    leaves your account. Amounts are capped at a sensible maximum per withdrawal.</td>
  </tr>
</table>

When you save, the app stores the fee **as calculated at that moment** for your card, along with the distance to
the nearest free ATM. History stays correct even if you later switch banks, and that distance is what the
*avoidable fees* insight uses.

## 5. History

<table>
  <tr>
    <td width="33%"><img src="screenshots/history-empty.png" alt="Empty history" /></td>
    <td width="33%"><img src="screenshots/history.png" alt="History" /></td>
    <td width="33%"><img src="screenshots/history-undo.png" alt="Undo delete" /></td>
  </tr>
  <tr>
    <td><b>Empty state.</b> Three ways to start: log a withdrawal, find an ATM on the map, or load sample
    data.</td>
    <td><b>Grouped by month.</b> Each month header shows the amount withdrawn and the fees. The two cards at the
    top cover the current month.</td>
    <td><b>Swipe to delete</b> with an undo snackbar. Tap a row to change its amount, and the fee is
    recalculated.</td>
  </tr>
</table>

**Sample data** creates 32 withdrawals spread over the last six months. A few always land in the current week
and month, so every insight has something to show. About 60 % are at free ATMs.

## 6. Insights

<table>
  <tr>
    <td width="50%"><img src="screenshots/insights.png" alt="Insights overview" /></td>
    <td width="50%"><img src="screenshots/insights-trends.png" alt="Trends and avoidable fees" /></td>
  </tr>
  <tr>
    <td><b>Overview.</b> Pick <i>Week</i> (last 7 days), <i>Month</i> or <i>Year</i>. The hero card compares fees
    with the previous period. Tiles show the amount withdrawn, the number of withdrawals, the share that was
    free and the average withdrawal.</td>
    <td><b>Trend chart</b> of amounts withdrawn or fees paid: daily bars for a week, the last six months for a
    month view, and twelve months for a year. Below it are <b>avoidable fees</b> (paid while a free ATM was
    within 500 m) and your <b>top ATMs</b> by visits.</td>
  </tr>
</table>

All of this maths lives in `InsightsCalculator` in the `:domain` module and is unit tested with a fixed clock.

## 7. Summary notifications

<img src="screenshots/notification.png" alt="Monthly summary notification" width="420" />

- A **weekly summary** every Monday and a **monthly report** on the 1st, each switched on or off separately in
  Profile.
- Tapping the notification opens the Insights tab.
- A daily WorkManager job asks `SummaryPlanner` whether today is a summary day. A single daily job is
  sturdier than two exact alarms: it survives reboots and Doze, and needs no exact-alarm permission.
- **Send a preview** in Profile shows this month's notification straight away, which is handy for demos.

## 8. Profile and settings

<table>
  <tr>
    <td width="50%"><img src="screenshots/profile.png" alt="Profile" /></td>
    <td width="50%"><img src="screenshots/profile-dark.png" alt="Profile in dark mode" /></td>
  </tr>
</table>

- **Your card**: change bank at any time. The map recolours immediately, and past withdrawals keep their fees.
- **Name**: optional. It's only used for the greeting.
- **Theme**: System, Light or Dark.
- **Language**: opens Android's per-app language settings (English or Slovenian).
- **Notifications**: weekly and monthly toggles, a warning if notifications are blocked, and *Send a preview*.
- **About**: version, a demo-data disclaimer, open-source licences and *Reset app*, which deletes all data and
  returns to onboarding.

## 9. Dark mode

<table>
  <tr>
    <td width="33%"><img src="screenshots/map-dark.png" alt="Map in dark mode" /></td>
    <td width="33%"><img src="screenshots/history-dark.png" alt="History in dark mode" /></td>
    <td width="33%"><img src="screenshots/insights-dark.png" alt="Insights in dark mode" /></td>
  </tr>
</table>

The dark theme was designed alongside the light one rather than generated from it. Surfaces are near-black
greys (not pure black, which smears on OLED screens when scrolling), the ember accent gets a little brighter,
and the map switches to a dark style. More in [DESIGN.md](DESIGN.md).

## 10. Slovenian

<table>
  <tr>
    <td width="50%"><img src="screenshots/slovenian-insights.png" alt="Insights in Slovenian" /></td>
    <td width="50%"><img src="screenshots/slovenian-history.png" alt="History in Slovenian" /></td>
  </tr>
</table>

Every string is translated, including Slovenian's four plural forms (one / two / few / other):
*1 zabeležen dvig, 2 zabeležena dviga, 3 zabeleženi dvigi, 5 zabeleženih dvigov*. Money always uses the Slovenian format (`4,15 €`), whatever the
language.
