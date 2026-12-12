# 2014 Subaru Forester 2.5

Hangar 18 was written to diagnose this car: a 2014 Forester with the 2.5 litre FB25 engine and the CVT.

From 0.2.2, the app recognizes this car by its VIN the first time it connects and sets its [[Garage]] entry up for you: the definitions below, and several values per request. Before that, or to reload them, use **Settings → Manufacturer data → 2014 Forester 2.5**.

## What the set contains

| Key | Value | Asked of |
| --- | --- | --- |
| `cvt_c` | CVT fluid temperature | transmission (7E1) |
| `learned_timing_deg` | Learned ignition timing | engine (7E0) |
| `inj_pw_ms` | Injector pulse width | engine |
| `pedal_pct` | Accelerator pedal | engine |
| `maf_v` | Air flow sensor voltage | engine |
| `vvt_in_r_deg`, `vvt_in_l_deg` | Intake cam advance, right and left | engine |
| `target_rpm` | Target idle speed | engine |
| `batt_a`, `batt_c` | Battery current and temperature | engine |
| `oil_level_ok` | Oil level switch | engine |

## How sure these are

On drives in December 2026 the ten engine values answered and looked plausible at idle and on the road: injector pulse width around 2.7 ms at idle, air flow sensor 1.1 to 2.5 V, battery current a few amps, target idle 650 rpm warm.

- **CVT fluid temperature** is identifier `10D2` on the transmission computer (`7E1`), raw value minus 50. This car lists it, other Subaru CVT owners report the same identifier, and it read 63 °C beside 61 °C coolant on a warm restart. It has not yet been watched through a warm-up, so compare it with coolant on a cold start: it should begin near the outside temperature and climb more slowly. The identifier usually published (`1017`) is refused by this car.
- **Alternator duty** (`10B2`) was removed. It never moved from 66 to 68, so it is something else.

A session with **List what the car offers** on found 112 identifiers on the engine computer and 61 on the transmission computer, most of which nobody has published a meaning for.

## Standard values

A first real drive on this car (Veepeak classic Bluetooth adapter, Android) found 43 standard parameters supported and recorded them with no link errors, including both fuel trims, wideband air/fuel ratio and current, rear oxygen sensor, commanded purge and EGR, catalyst temperature, and pedal and throttle positions. The car reports no fuel pressure over OBD.

If you have this car and can confirm or correct a definition, please [open an issue](https://github.com/drlholloway/hangar18/issues) with the raw `rx` lines from your log.
