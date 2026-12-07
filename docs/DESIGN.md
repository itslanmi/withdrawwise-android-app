# Design system

WithdrawWise uses a small custom design system on top of Material 3. The look is inspired by Ljubljana's city
apps such as Urbana: the map comes first, with soft rounded cards, bold black pill buttons, a floating bottom
bar and one warm accent colour.

<table>
  <tr>
    <td width="25%"><img src="screenshots/map.png" alt="Light map" /></td>
    <td width="25%"><img src="screenshots/insights.png" alt="Light insights" /></td>
    <td width="25%"><img src="screenshots/map-dark.png" alt="Dark map" /></td>
    <td width="25%"><img src="screenshots/insights-dark.png" alt="Dark insights" /></td>
  </tr>
</table>

All tokens live in [`ui/theme`](../app/src/main/java/io/github/itslanmi/withdrawwise/ui/theme). Shared
components live in [`ui/components`](../app/src/main/java/io/github/itslanmi/withdrawwise/ui/components).

## Principles

1. **The map is the home screen.** Controls float above it, and nothing permanently covers it.
2. **Colour means money.** Green, amber and red are reserved for fees. The brand accent (ember) is used for
   emphasis, never to mean "expensive".
3. **One primary action per screen**, shown as a solid black (light) or white (dark) pill.
4. **Numbers are the headline.** Amounts use a large weight with small superscript cents, like a price tag.
5. **Light and dark are designed together.** Every colour has a hand-picked dark counterpart.

## Colour

### Brand and neutrals

| Token | Light | Dark | Used for |
|---|---|---|---|
| `primary` (Ember) | `#E8643A` | `#FF7E4F` | Selected nav item, FAB, highlights |
| Brand gradient | `#E8643A → #FFA26B` | `#D9542A → #FF7E4F` | Hero cards, onboarding coin |
| `inverseSurface` | Ink `#15171F` | Snow `#F3F4F6` | Primary pill buttons |
| `background` | Paper `#FFFFFF` | Night `#0D0E12` | Screens |
| Surface containers | Mist `#F7F7F9 … #E2E3E8` | Night `#15171C … #2A2D36` | Cards, tiles, chips |

### Fee colours (semantic)

| Tier | Light | Dark |
|---|---|---|
| Free | `#16A06A` | `#3CD996` |
| Low (≤ 1,50 €) | `#E59A0B` | `#FFC041` |
| High | `#E5484D` | `#FF6B70` |

Dark variants are **lighter and less saturated**, which keeps contrast on near-black surfaces without glowing.

### Beyond Material's colour scheme

Material 3's `ColorScheme` has no slot for "fee free" or "nav bar". Rather than misuse `tertiary` or `error`,
the theme adds an `ExtendedColors` class through a `CompositionLocal`:

```kotlin
Text(fee, color = MaterialTheme.extended.feeHigh)
```

That keeps every component theme-aware. Switching to dark mode swaps the whole set at once.

## Typography

[Poppins](https://fonts.google.com/specimen/Poppins) is bundled in `res/font` (Regular, Medium, SemiBold, Bold),
so text looks the same on every device and nothing is downloaded at runtime.

| Style | Size / line | Weight | Example |
|---|---|---|---|
| `displayLarge` | 52 / 60 | Bold, tight tracking | Big amounts |
| `headlineLarge` | 30 / 38 | Bold | Screen titles ("History") |
| `titleLarge` | 20 / 28 | SemiBold | Sheet titles |
| `titleMedium` | 16 / 24 | SemiBold | List item titles |
| `bodyLarge` | 16 / 24 | Regular | Paragraphs |
| `labelLarge` | 14 / 20 | SemiBold | Buttons, chips |

`AmountText` draws money as **large euros, superscript cents and a small €** (`4¹⁵ €`). It's the visual
signature of the app.

## Shape

| Token | Radius | Used for |
|---|---|---|
| `small` | 12 dp | Inputs |
| `medium` | 18 dp | List rows |
| `large` | 24 dp | Cards, tiles |
| `extraLarge` | 32 dp | Bottom sheets, hero cards |
| `TileShape` | 30 % | Bank badges, map pins, icon tiles (a soft "squircle") |
| `CircleShape` | — | Pill buttons, chips, the floating nav bar |

## Components

| Component | File | Notes |
|---|---|---|
| `PillButton` | `Buttons.kt` | Primary (black/white), Accent (ember), Tonal, Outline. 56 dp tall, fully rounded |
| `CircleIconButton`, `MapControlButton` | `Buttons.kt` | Round icon buttons. The map version has a shadow |
| `FloatingNavBar` | `navigation/FloatingNavBar.kt` | Dark pill that floats above content. The selected tab expands with its label |
| `SegmentedPills` | `SegmentedPills.kt` | Week / Month / Year and the theme picker |
| `HeroCard` | `Cards.kt` | Gradient hero card (Insights, Profile) |
| `IconTile`, `MonogramTile` | `Tiles.kt` | Squircle icon and initials tiles |
| `AmountText` | `AmountText.kt` | Money with superscript cents |
| `FeeBadge` | `FeeBadge.kt` | "Free" / "1,20 €" chip with a tier dot |
| `BankMonogram`, `BankOptionList` | `BankComponents.kt` | Bank initials on its brand colour, and the bank picker |
| `BarChart` | `BarChart.kt` | Animated rounded bars. The current period is highlighted in ember |
| `AtmPin` | `feature/map/AtmPin.kt` | Map marker drawn in Compose and coloured by fee tier |

## Icons

[Material Symbols **Rounded**](https://fonts.google.com/icons) (Apache 2.0), imported as about 60 vector drawables
(`res/drawable/ic_*.xml`, with `_filled` variants for selected states). Rounded matches Poppins' geometry better
than the default Outlined set. Vector drawables are used instead of the `material-icons-extended` library,
which adds several megabytes before R8 shrinking.

## Dark mode

- **System / Light / Dark**, stored in DataStore and applied before the first frame, so there is no flash.
- Backgrounds are near-black (`#0D0E12`), not pure black. Pure black next to bright text causes "smearing" on
  OLED screens while scrolling.
- The map loads `map_style_dark.json`, so tiles match the UI.
- The status bar and navigation bar icons switch colour with the theme (`enableEdgeToEdge` with a per-theme
  `SystemBarStyle`).

## Motion

- Bottom sheets and the nav bar use Material's default spring motion.
- Chart bars animate in from zero when the period changes.
- Map camera moves (search result, *Nearest free*, *Show* in the savings tip) are animated, so you can see where
  you jumped to.

## Localisation

- English (`values/`) and Slovenian (`values-sl/`) for every user-facing string. Brand names and licence
  lines are marked `translatable="false"`.
- Slovenian has four plural categories (`one`, `two`, `few`, `other`), and every `<plurals>` entry defines all
  of them.
- `res/xml/locales_config.xml` lets Android 13+ show a per-app language picker. *Profile → Language* opens it.
- Money and distances always use Slovenian number formatting (`1.234,50 €`, `1,2 km`), because the currency
  and the city are Slovenian whatever the UI language.

## Accessibility

- Map pins are announced by ATM name, icon-only buttons have content descriptions, and the chart reads
  its values to TalkBack (*"Jul: 550 €, Aug: 290 €, …"*).
- Fee tiers are never shown by colour alone. Fees always appear as text too (`Free`, `1,20 €`).
- Touch targets are at least 44 dp, and primary buttons are 56 dp.
