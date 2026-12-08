# 2014 Subaru Forester 2.5

Hangar 18 was written to diagnose this car: a 2014 Forester with the 2.5 litre FB25 engine and the CVT. **Settings → Manufacturer data → 2014 Forester 2.5** loads its definitions.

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
| `alt_duty_pct` | Alternator duty | engine |
| `batt_a`, `batt_c` | Battery current and temperature | engine |
| `oil_level_ok` | Oil level switch | engine |

## How sure these are

**They have not yet been confirmed on the car.** The identifiers and scaling are facts taken from lists Subaru owners have published. Treat the first session as a check:

- `cvt_c` should sit near coolant temperature on a fully cold start and lag behind it as the car warms. Its offset is the least certain value in the set.
- The others should be plausible: pedal 0% at rest, air flow sensor voltage rising with engine speed, battery temperature near ambient.
- Some 2014 and 2015 Forester owners have reported that their cars do not answer these requests at all. If none answer, the app drops them and says so in the log's events.

Turn on **List what the car offers** for one session. The engine computer on this model announces well over a hundred identifiers, most of which nobody has published a meaning for; the log will hold a raw reading of each.

## Standard values

A first real drive on this car (Veepeak classic Bluetooth adapter, Android) found 43 standard parameters supported and recorded them with no link errors, including both fuel trims, wideband air/fuel ratio and current, rear oxygen sensor, commanded purge and EGR, catalyst temperature, and pedal and throttle positions. The car reports no fuel pressure over OBD.

If you have this car and can confirm or correct a definition, please [open an issue](https://github.com/drlholloway/hangar18/issues) with the raw `rx` lines from your log.
