# 2014 Subaru Forester 2.5

Hangar 18 was written to diagnose this car: a 2014 Forester with the 2.5 litre FB25 engine and the CVT.

From the version after 0.2.1, the app recognizes this car by its VIN the first time it connects and sets its [[Garage]] entry up for you: the definitions below, and several values per request. Before that, or to reload them, use **Settings → Manufacturer data → 2014 Forester 2.5**.

## What the set contains

| Key | Value | Asked of |
| --- | --- | --- |
| `learned_timing_deg` | Learned ignition timing | engine (7E0) |
| `inj_pw_ms` | Injector pulse width | engine |
| `pedal_pct` | Accelerator pedal | engine |
| `maf_v` | Air flow sensor voltage | engine |
| `vvt_in_r_deg`, `vvt_in_l_deg` | Intake cam advance, right and left | engine |
| `target_rpm` | Target idle speed | engine |
| `alt_duty_pct` | Alternator duty (unconfirmed) | engine |
| `batt_a`, `batt_c` | Battery current and temperature | engine |
| `oil_level_ok` | Oil level switch | engine |

## How sure these are

On a drive in December 2026 all eleven engine values answered, and ten looked plausible at idle and on the road: injector pulse width around 2.7 ms at idle, air flow sensor 1.1 to 2.5 V, battery current a few amps, target idle 650 rpm warm.

Two things did not hold up:

- **CVT fluid temperature.** The identifier owners publish for Torque and ScanGauge (`1017`, asked of the transmission at `7E1`) is refused by this car's transmission computer with "request out of range". It has been removed from the set until the right one is found.
- **Alternator duty** read 67 on every sample. A value that never moves is probably something else.

Turn on **List what the car offers** for one session. The engine computer on this model announces well over a hundred identifiers, most of which nobody has published a meaning for; the log will hold a raw reading of each, and of whatever the transmission computer has.

## Standard values

A first real drive on this car (Veepeak classic Bluetooth adapter, Android) found 43 standard parameters supported and recorded them with no link errors, including both fuel trims, wideband air/fuel ratio and current, rear oxygen sensor, commanded purge and EGR, catalyst temperature, and pedal and throttle positions. The car reports no fuel pressure over OBD.

If you have this car and can confirm or correct a definition, please [open an issue](https://github.com/drlholloway/hangar18/issues) with the raw `rx` lines from your log.
