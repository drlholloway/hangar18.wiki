# Trouble codes

The **Vehicle** tab shows the codes read at the start of the session and re-read while it runs. Each has its meaning in plain language. About 600 generic codes are described; manufacturer-specific ones (P1xxx, and most chassis and body codes) show only their family, because they mean different things on different makes.

## The three lists

| List | What it means |
| --- | --- |
| **Stored** | Confirmed faults. These light the check engine light. |
| **Pending** | Seen on this or the last drive, not yet confirmed. A pending code is the earliest warning you get. |
| **Permanent** | Confirmed codes that only the car can clear, by passing its own test. They survive a scan-tool clear and a battery disconnect. |

## Freeze frame

When a code sets, the car stores a snapshot of engine conditions at that moment: speed, load, temperature, fuel trims. The app saves it at the start of every session. It is erased when codes are cleared.

## Clearing codes

**Vehicle → Clear codes…** is the one thing in the app that changes the car. It opens a dialog that says what goes:

- stored and pending codes, and the check engine light;
- the freeze frame;
- the readiness monitors, which take days of normal driving to complete again. A car with incomplete monitors can fail an emissions inspection.

You have to tick "I understand" before the button works. The log keeps what was read before and after. Permanent codes are not cleared; only the car removes those.

<img src="https://raw.githubusercontent.com/drlholloway/hangar18/main/docs/screenshots/clear_codes.png" width="260">

If you are diagnosing a fault, record a session before clearing anything.
