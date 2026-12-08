# Analyzing a log

A log is a text file named `obd_YYYYMMDD_HHMMSS.obd.jsonl`, one JSON record per line. The full format is in [docs/log-format.md](https://github.com/drlholloway/hangar18/blob/main/docs/log-format.md). Values are always metric, as the OBD standard defines them; the app converts to US units only on screen.

## In the app

Open a session on the **Sessions** tab:

- **Chart** and **Route**: see [[Charts and the route map]].
- **Trouble codes** with their meaning, and the freeze frame.
- **Signals**: minimum, mean and maximum of every value.
- **States**: when text values changed (open and closed loop, monitors not ready).
- **Copy summary**: a text digest for pasting somewhere.
- **Export CSV**: a table for a spreadsheet.
- **Share log**: the log file itself.

## The summary

From a checkout of the repository:

```sh
just summarize path/to/obd_20261207_181011.obd.jsonl
```

It prints the car and adapter, trouble codes with descriptions and freeze frame, state changes, per-signal statistics with the time of each extreme, fuel trims by operating condition, your marks, and link errors. Add `--json` for the same as JSON.

### Fuel trim by condition

```
Fuel trim by condition (mean %, positive adds fuel; total = short + long)
  open loop   b1 short  +0.2  long  -1.9  total  -1.7  (88 samples)
  warming up  b1 short  -0.3  long  -2.6  total  -2.9  (148 samples)
  idle        b1 short  -0.1  long  -2.1  total  -2.2  (134 samples)
  cruise      b1 short  -0.4  long  -2.4  total  -2.8  (398 samples)
  high load   b1 short  +0.7  long  -3.9  total  -3.2  (32 samples)
```

Where a correction shows up is most of a rich or lean diagnosis. These are general rules of thumb, not a verdict:

| Trims are off… | Points toward |
| --- | --- |
| mostly at idle, fine at cruise | unmetered air (lean) or fuel getting in outside the injector command, such as a purge valve stuck open (rich) |
| at all conditions, about the same | the air flow sensor's reading, or fuel pressure |
| mostly while warming up | thermostat or coolant temperature sensor |
| barely at all, yet a code sets | the front air/fuel sensor itself |

Total trims within about ±5% are normal. Codes for "system too lean" or "too rich" usually set well past ±20%.

## CSV

```sh
just csv path/to/log.obd.jsonl --fill -o out.csv
```

`--fill` carries each value forward so every row is complete. The CSV drops things that are not time series: the code lists, the freeze frame and the raw replies. Keep the `.obd.jsonl`.

## With an AI assistant

Give the assistant the `.obd.jsonl` file, not the CSV: it holds the pending and permanent code lists, the freeze frame and the adapter's raw replies. Say what car it is and what you are chasing. The summary above is a good first thing to ask it to produce.

Remember what is in the file before you send it anywhere: see [[Privacy and safety]].

## If a value looks wrong

Each query keeps the adapter's raw reply (`rx`) next to the decoded values (`d`). Trust the raw reply. When a decoder is fixed, `obd2 redecode` regenerates the values in old logs.
