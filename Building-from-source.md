# Building from source

You need [Flutter](https://flutter.dev) 3.47 or later and [just](https://github.com/casey/just). For Android, the Android SDK; for macOS, Xcode.

```sh
git clone https://github.com/drlholloway/hangar18.git
cd hangar18
just get           # fetch dependencies
just test          # every package's tests and the app's widget tests
just analyze
just run-macos     # or: just run-android
```

## Layout

A pub workspace; dependencies flow downward.

| Path | What it is |
| --- | --- |
| `packages/obd2_protocol` | Pure Dart: reply parsing, the value table and decoders, trouble codes, the command policy |
| `packages/obd2_transport` | The link to an adapter, the command channel, the serial link, the simulated car |
| `packages/obd2_log` | The session log: records, writer, reader, summary, CSV |
| `packages/obd2_device` | Adapter setup, the session and the polling loop |
| `tools/obd2_cli` | `obd2`: summarize, csv, redecode, ports, log |
| `apps/obd2tech` | The Flutter app |

`PLAN.md` explains the design and its decisions; `CLAUDE.md` has the conventions and the safety rules; `docs/log-format.md` is the log's contract.

## Command line

```sh
just summarize FILE            # digest a log (add --json)
just csv FILE --fill -o out.csv
just log --demo --seconds 20   # record from the simulated car
just ports                     # serial ports that might be an adapter
just log --port /dev/cu.OBDII  # record from a paired adapter on a Mac
```

## Contributing

Issues and pull requests are welcome. Two rules are not negotiable:

- **The app only reads**, apart from the confirmed clear-codes path. Do not widen the command policy.
- **Never commit a real log.** They contain a VIN and possibly a route. Test fixtures are synthetic.

A decoder fix for a real-world quirk should come with the raw reply lines that showed the problem, as a test case.

The project is licensed under AGPL-3.0-only.
