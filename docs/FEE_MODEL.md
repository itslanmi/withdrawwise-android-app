# Fee model

How WithdrawWise decides what a withdrawal costs. All of it is in the pure-Kotlin `:domain` module
(`FeeCalculator`, `FeeRule`, `Money`) and covered by unit tests.

> The banks, fees and partnerships in the seed data are **made up for the demo**. The model is meant to be
> realistic. The numbers are not.

## The rules

A withdrawal has two possible charges:

```
total = issuer fee      what your card's bank charges you
      + surcharge       what the ATM's operator adds on top
```

The calculator works through these in order:

1. **Your own bank's ATM → free.** No issuer fee, no surcharge.
2. **A partner bank's ATM → the issuer fee is waived.** Partnerships are listed per bank (`freePartners`).
3. **Any other ATM → your bank's `otherAtmFee`** applies.
4. **Independent operators** (here, Euronet) don't issue cards. They add an `atmSurcharge` on top of step 3.
5. **No bank selected → everything shows as free.** The map then asks you to pick a bank instead of guessing.

The map, the detail sheet and the ATM picker all quote a **typical 50 € withdrawal**
(`FeeCalculator.TypicalAmount`). The log sheet quotes the exact amount you enter.

## Fee rules

Each fee is a `FeeRule`:

```kotlin
FeeRule(flat = 0,75 €, percent = 0.3 %, min = 1,00 €, max = null)
fee = clamp(flat + percent × amount, min, max)
```

The percentage is stored in **basis points** (0.3 % = 30 bp) and rounded half-up to whole cents with
`BigDecimal`. This keeps the maths exact and free of floating-point surprises.

**Example**: Intesa card at another bank's ATM (`flat 0,75 € + 0,3 %, min 1,00 €`):

| Amount | Flat + percentage | After the minimum | Fee |
|---|---|---|---|
| 50 € | 0,75 + 0,15 = 0,90 € | raised to 1,00 € | **1,00 €** |
| 200 € | 0,75 + 0,60 = 1,35 € | — | **1,35 €** |

## Worked examples

With an **OTP banka** card (OTP charges 1,20 € at other banks' ATMs):

| ATM | Issuer fee | Surcharge | Total | Tier |
|---|---|---|---|---|
| OTP Kongresni trg | 0 € (own bank) | 0 € | **Free** | 🟢 Free |
| NLB Nama | 1,20 € | 0 € | **1,20 €** | 🟠 Low |
| Euronet Prešernov trg | 1,20 € | 2,95 € | **4,15 €** | 🔴 High |

With a **Sparkasse** card (Sparkasse and Addiko are partners):

| ATM | Issuer fee | Surcharge | Total |
|---|---|---|---|
| Addiko Bežigrad | 0 € (partner) | 0 € | **Free** |
| NLB Nama | 0,95 € | 0 € | **0,95 €** |

## Tiers and colours

| Tier | Rule | Colour |
|---|---|---|
| Free | total = 0 | green |
| Low | total ≤ 1,50 € (`LowFeeThreshold`) | amber |
| High | total > 1,50 € | red |

## Fees are frozen when you log

When you log a withdrawal, `WithdrawalLogger` stores:

- the **fee calculated at that moment** for your current card, and
- `freeAlternativeMeters`: the distance to the nearest ATM that was free for you (only when you paid a fee).

So if you switch banks later, your history still shows what you actually paid. Editing the amount recalculates
the fee for that ATM and keeps the original timestamp.

## Avoidable fees

The Insights screen adds up fees from withdrawals whose `freeAlternativeMeters` is **500 m or less**
(`InsightsCalculator.AvoidableWithinMeters`). This gives the *"11,35 € could have been saved"* card. Fees paid
with no free ATM nearby don't count, because there was no reasonable alternative.

## Money

`Money` is a value class holding **euro cents as a `Long`**. Doubles are never used for money. Formatting always
uses Slovenian conventions (`1.234,50 €`) whatever the app language, because the amounts are euros in Slovenia.

## Seed data

The data is bundled in [`app/src/main/assets/seed`](../app/src/main/assets/seed), read once by
`AssetDirectoryRepository`, and parsed by `SeedParser` with kotlinx.serialization.

### `banks.json`

```jsonc
{
  "id": "sparkasse",            // referenced by ATMs and partner lists
  "name": "Sparkasse",
  "shortName": "SP",            // shown in the coloured bank badge
  "color": "#DB2777",           // badge colour, #RRGGBB
  "issuesCards": true,          // false for operators such as Euronet (can't be picked as "your bank")
  "otherAtmFee": { "flat": 0.95 },                 // euros; also "percent", "min", "max"
  "freePartners": ["addiko"],   // banks whose ATMs are free for this bank's cards
  "atmSurcharge": { "flat": 0 } // extra charged by this bank's ATMs to foreign cards
}
```

Amounts in JSON are **decimal euros** (easy to edit by hand). They're converted to cents when parsed.
`percent` is a plain percentage (`0.3` means 0.3 %).

### `atms_ljubljana.json`

```json
{
  "id": "lj-001",
  "name": "Euronet Prešernov trg",
  "address": "Prešernov trg 1",
  "area": "Center",
  "lat": 46.05132,
  "lng": 14.50613,
  "bank": "euronet",
  "open24h": true,
  "contactless": true
}
```

### Adding an ATM or a bank

1. Add the entry to the JSON file.
2. Run `./gradlew :app:testDebugUnitTest`. `SeedDataTest` guards the data:
   - IDs are unique.
   - Every ATM's `bank` and every partner ID exists.
   - Every ATM lies within Ljubljana's bounds.
   - Every card-issuing bank has at least one free ATM in the city.
   - Independent operators are always in the expensive tier.
