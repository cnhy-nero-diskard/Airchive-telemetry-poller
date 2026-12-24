# Discovery findings

What the **actual device** does, as opposed to what the API documentation and
the SDK source imply. Three assumptions in the design are load-bearing and can
only be settled by observation; this file is where the answers live.

Recorded from `airchive discover` on **2026-08-23**. Both commands are read-only
and issue no control command.

> **Gate B passed on 2026-08-23.** The day boundary was settled by the first
> observation across midnight, and unattended operation is closed out in
> [section 9](#9-unattended-operation--task-97-closed-2026-12-24).

---

## 1. Device identity

| Field | Value |
|---|---|
| `deviceId` | `d7dc30c9698797295acbb90ee543447738db8f7b3d5cff230eb66978a855be3a` |
| Alias | `Air Conditioner` |
| Model name | `WIN_056905_WW` |
| Device type | `DEVICE_AIR_CONDITIONER` |
| Devices on the account | 1 (this one) |
| Recorded on | 2026-08-23 |

---

## 2. Energy property — settled

| Question | Answer |
|---|---|
| Properties in `energy_profile["result"]["property"]` | **`["energyUsage"]`** — one only |
| Property configured | `energyUsage` |
| Unit reported by the API | **none — the response carries no unit field at all** |
| Decimal places observed | **0** — the counter is a plain integer |
| Sample value | `462` for 2026-08-23 |

**The property is `energyUsage`, not `energyConsumption`.** The provisional
schema guessed the latter, and the design's instruction to read the name from
the device's own energy profile rather than hard-coding it is the only reason
this was caught before it became a silent failure.

Actual response shape:

```json
{
  "resultCode": "0000",
  "result": {
    "dataList": [
      { "usedDate": "20260823", "energyUsage": 462 }
    ],
    "property": ["energyUsage"]
  }
}
```

Three things here differ from every shape the extractor originally guessed:

- the record list is `dataList` (not `energyData`/`usageData`/…)
- the date key is `usedDate` (not `date`/`startDate`/…)
- the value key **is the property name itself**, `energyUsage`

The extractor reported *"no numeric reading could be located"* rather than
inventing a value — which is the behaviour the spec demands — and
`airchive/thinq/payloads.py` has since been reconciled against the real shape,
with a regression test pinned to this exact payload.

### The unit is watt-hours — established by cross-check, not by the API

The API reports no unit anywhere in the response. The unit was settled instead
by comparing the counter against LG's own display for the same day:

| Source | Reading | Time |
|---|---|---|
| ThinQ Connect API | `509` | 2026-08-23 20:44 |
| **LG ThinQ app** | **0.54 kWh** | 2026-08-23 ~20:50 |

540 Wh against a counter reading 509 and climbing ~185/hour — **the unit is
watt-hours**, and the observed rate of ~185 Wh/h means the unit averages ~185 W,
consistent with an inverter compressor holding 26 °C rather than running at full
load.

Because the API itself asserts nothing, this is recorded as
`LG_ENERGY_UNIT=Wh` and stored on every observation as:

```json
"energy": { "unit": "Wh", "unitSource": "configured" }
```

`unitSource` distinguishes an operator-established unit from a device-reported
one. A device that ever starts reporting its own unit overrides this
automatically and is marked `"device"`. Without it the series would be a column
of bare integers whose obvious reading — kilowatt-hours — is wrong by a factor
of a thousand.

**Note on early records without a unit.** Observations from `20260823T124000Z`
through `20260823T162000Z` carry `unit: null`, and most lack the `unitSource`
key entirely. Two separate causes: the very first record predates the feature,
and the first deployed image was built before it and pushed without a rebuild,
so the Cloud Run job read an environment variable its code did not know about.

They are left as written rather than backfilled, on the same principle that
governs the whole series: it is append-only, and those records honestly reflect
what the collector knew when it wrote them. Nothing is unrecoverable — the raw
values are intact and the unit is documented here.

`collectorVersion` separates them cleanly, which is what that field is for:

```
20260823T162500Z   82  Wh    configured   0.1.1
20260823T162000Z   64  null  (absent)     0.1.0
```

Any reader must therefore tolerate `unit` and `unitSource` being absent on
records written by `0.1.0`.

### Consequence: integer arithmetic, zero decimal places

The counter has no fractional part, so interval deltas are whole numbers. The
`Decimal` pipeline handles this correctly — quantization takes its precision
from the source values, so a zero-decimal counter yields zero-decimal intervals
and no spurious digits appear. The `8.751 − 8.732 = 0.019` examples throughout
the docs are illustrative of the *arithmetic*, not of this device's values.

---

## 3. Gate B — does the current-day counter advance intraday?

**This is the assumption the entire project rests on.** The official API exposes
no instantaneous power property, so if LG only updates the daily counter once a
day, sub-daily energy resolution is impossible through a supported source and
the collector's value narrows to state-only history.

| Question | Answer |
|---|---|
| Does the value change within the day? | **Yes** |
| Observation window | 2026-08-23 20:32 → 22:32 Manila (2h00m, 120 samples at 60s) |
| Samples yielding a usable value | **120 of 120** — no failures, no rate limiting |
| Number of intraday increases observed | **24** |
| Smallest increment seen | **15** (Wh) |
| Apparent update latency | min **243s** / median **303s** / max **307s** |
| Longest run of an unchanged value | 5 samples (~300s) |
| Evidence of cached or repeated values | Repeats are the provider's ~5-minute update period, not caching: the value holds steady then steps cleanly |
| Retroactive downward revisions | **none observed** in 2 hours |
| Implied unit (see §2) | 462 → 844 = 382 over 2h01m ≈ **190 Wh/h ≈ 190 W**, independently consistent with the app cross-check |

**Verdict:**

- [x] **Passes** — the counter advances intraday; five-minute sampling is
      meaningful.
- [ ] ~~Fails~~ — not applicable.

```
samples taken:        120 (120 with a usable value)
unit reported:        (unreported)
decimal places:       0
first value:          462 at 2026-08-23T20:32:14.856774+08:00
last value:           844 at 2026-08-23T22:32:42.215080+08:00
local days covered:   2026-08-23
intraday increases:   24
intraday decreases:   0  (retroactive provider revisions)
smallest increment:   15
update latency:       min 243s / median 303s / max 307s between observed changes (sampled every 60s)
longest unchanged run: 5 samples (~300s)

VERDICT: the current-day counter DOES advance intraday. Gate B passes; sub-daily
energy resolution is viable at this cadence.
```

### What the update latency means for the poll cadence

LG refreshes this counter every **~303 seconds median**, against a configured
poll interval of **300 seconds**. The two are close enough that the phase drifts
slowly: most slots capture exactly one provider update, but roughly once every
few hours a slot straddles the boundary and records `0`, with the following slot
recording a double increment.

That is expected behaviour, not a defect, and it is precisely why
`UNCHANGED_COUNTER` exists and why intervals use actual `observedAt` timestamps
rather than the nominal cadence. Nothing is lost: the raw cumulative values make
the true consumption recoverable across any pair of samples.

Raising `POLL_INTERVAL_SECONDS` to 600 would remove most of the aliasing and
halve the API calls, at the cost of half the resolution. **Kept at 300**, because
the resolution is the point of the project and the aliasing is both marked and
recoverable.

---

## 4. The LG day boundary — settled: Asia/Manila midnight

The daily bucket resets on a timezone owned by LG and the device, which may not
be the collector's configured one. A wrong boundary silently corrupts every
day-rollover reconstruction.

| Question | Answer |
|---|---|
| Observed reset time (local clock) | **00:00 Asia/Manila** (16:00 UTC) on 2026-08-24 |
| Configured `LG_DAY_TIMEZONE` | `Asia/Manila` |
| Do they agree? | **Yes** — no discrepancy to report |
| Any timezone the API itself exposes | **none** — neither the profile, the state, nor the usage response carries one; `usedDate` is a bare `YYYYMMDD` |

Observed directly in the deployed series:

```
20260823T155500Z  23:55 Manila  raw 1114   +16  NORMAL
20260823T160000Z  00:00 Manila  raw    0   +16  DAY_ROLLOVER_RESOLVED
20260823T160500Z  00:05 Manila  raw   16   +16  NORMAL
```

The counter reset from 1114 to 0 exactly at Manila midnight. Since the API
publishes no timezone anywhere, this could only ever have been established by
observation — which is why the design made it a gate rather than an assumption.

### The cross-midnight reconstruction, live

The rollover cycle fetched LG's finalized total for the closing day, cached it
in `dailyTotals/2026-08-23`, and reconstructed the interval:

```
finalPreviousDayTotal   1130   (LG's finalized total for 2026-08-23)
previous.rawDailyTotal  1114   (last reading before midnight, 23:55)
rawDailyTotal              0   (first reading of the new day, 00:00)

(1130 - 1114) + 0 = 16 Wh over 302s        status DAY_ROLLOVER_RESOLVED
```

**16 Wh is the strongest available evidence that this is right.** Every
neighbouring five-minute interval that night measured 15–17 Wh, and the air
conditioner did not change behaviour at midnight — so a correct cross-midnight
interval *must* be indistinguishable in magnitude from its neighbours. A naive
subtraction would have recorded −1114.

No deferral was needed: LG had already finalized the previous day by 00:00, so
the total was available on the first cycle of the new day, the queue in
`runtime/reconciliation` stayed empty, and no `DAY_ROLLOVER_UNRESOLVED` record
was produced. The deferred path therefore remains exercised only by tests; it
will be used if LG is ever slower to finalize.

---

## 5. Readable state properties this model exposes — settled

The SDK defines twelve AC resource groups. This device populates ten of them.
The collector stores exactly what is returned and invents nothing.

| Resource group | Present? | Properties observed |
|---|---|---|
| `runState` | yes | `currentState` (`NORMAL`) |
| `operation` | yes | `airConOperationMode` (`POWER_ON`) |
| `airConJobMode` | yes | `currentJobMode` (`COOL`) |
| `temperature` | yes | `currentTemperature` 28, `targetTemperature` 26, `unit` `C`; profile also advertises `minTargetTemperature`, `maxTargetTemperature`, `coolTargetTemperature` |
| `temperatureInUnits` | yes | a **list** carrying both scales: 28/26 `C` and 82/78 `F` |
| `airFlow` | yes | `windStrength` (`MID`), `windStrengthDetail` (`MID`) |
| `filterInfo` | yes | `filterLifetime` 192, `usedTime` 58 |
| `timer` | yes | all four absolute/relative start/stop timers, `UNSET`; profile advertises hour/minute components too |
| `sleepTimer` | yes | `relativeStopTimer` `UNSET` |
| `display` | yes | `light` (`ON`) |
| `powerSave` | **no** | absent from both profile and state |
| `airQualitySensor` | **no** | absent — no humidity or air-quality readings |
| `windDirection` | **no** | absent |
| `twoSetTemperature` | **no** | absent |

Answers to the design's open questions:

- **`powerSaveEnabled` does not exist on this model**, as a boolean or
  otherwise. The proposal's illustrative `energyControl: 40` likewise does not
  appear — it is not in the SDK's AC vocabulary and not on this device. Nothing
  is stored for either; they are simply absent.
- **Temperature unit is `C`**, and `temperatureInUnits` supplies the Fahrenheit
  conversion alongside it. Both are preserved verbatim, so no unit conversion is
  ever performed by the collector.
- **No humidity and no air-quality data** are available from this unit.

---

## 6. Rate limits

| Question | Answer |
|---|---|
| Published per-token call quota | not stated in the API response |
| Headroom above ~576 calls/day for one device | unknown; no limiting observed during discovery |
| Any `1306 EXCEEDED_API_CALLS` seen during validation | none so far |

---

## 7. Reconciliation against the provisional schema

- [x] `LG_ENERGY_PROPERTY` matches a property the device really exposes —
      corrected from `energyConsumption` to `energyUsage`.
- [x] The stored `unit` matches what the API reports — it reports none, so
      `null` is stored rather than an assumed `kWh`.
- [x] Interval quantization matches the observed decimal precision — zero
      decimals, handled by taking precision from the source values.
- [x] The energy extractor handles the real response shape — `dataList` /
      `usedDate` / property-named value, with a regression test.
- [x] `LG_DAY_TIMEZONE` matches the observed reset boundary — the counter
      resets at 00:00 Asia/Manila, exactly as configured.
- [x] The documented limitations in [operations.md](operations.md) match what
      was observed here.

---

## 8. Series health after the first day

Checked across every observation stored on 2026-08-23:

| | |
|---|---|
| Observations | 43, spanning `20260823T124000Z` … `20260823T162500Z` |
| **Negative intervals** | **0** — the invariant the day-rollover handling exists to protect |
| Anomalous records | 0 |
| Statuses | `NORMAL` 40, `DAY_ROLLOVER_RESOLVED` 1, `COARSE_INTERVAL` 1, `NEW_BASELINE` 1 |
| Flags raised | none |

Every status present is one that was *supposed* to appear: a baseline for the
first observation, one coarse interval across the gap between manual runs, one
resolved rollover at midnight, and normal intervals for everything else. No
`UNCHANGED_COUNTER` yet — expected, since the ~303s provider period drifts
against the 300s poll interval slowly enough that aliasing takes hours to
surface.

---

## 9. Unattended operation — task 9.7, closed 2026-12-24

Task 9.7 asked for three things. Each is answered from evidence already recorded
in this repository:

| Requirement | Evidence |
|---|---|
| At least 24 hours unattended, across midnight | [operations.md](operations.md#deployment), checked 2026-09-21: 1,567 completed cycles over 5.44 days after the service cutover. That is the full five-minute cadence (5.44 × 288 ≈ 1,567) across five Manila midnights, with no operator in the loop. |
| A resolved or explicitly unresolved rollover sample | `20260823T160000Z`, `DAY_ROLLOVER_RESOLVED`, reconstructed as 16 Wh ([section 4](#4-the-lg-day-boundary--settled-asiamanila-midnight)). |
| No negative interval | 0 in the first cross-midnight series ([section 8](#8-series-health-after-the-first-day)). The interval code cannot produce one: a same-day decrease becomes `ANOMALOUS_DECREASE` with a null interval, and a rollover either reconstructs a non-negative sum or stays `DAY_ROLLOVER_UNRESOLVED` (`test_same_day_decrease_never_yields_a_negative_interval`, `test_rollover_never_subtracts_across_midnight`). |

This closeout was written without live project credentials, so the series was
not re-queried for it. To re-check any window against the live data:

```bash
airchive anomalies --since 2026-09-15T00:00:00Z --until 2026-09-22T00:00:00Z
```

