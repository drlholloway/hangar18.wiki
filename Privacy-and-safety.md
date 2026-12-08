# Privacy and safety

## What the app can do to the car

It reads. The commands it may send are fixed in one place in the code and checked before anything goes to the adapter:

- the read-only diagnostic services: live data, freeze frame, stored / pending / permanent codes, monitor results, vehicle information;
- reading one manufacturer identifier at a time (UDS service 22);
- a short list of adapter commands that change nothing permanent.

It cannot run actuator tests, write to any computer, reprogram anything, or change the adapter's stored configuration. The adapter console in Settings is held to the same list.

**The one exception is clearing codes**, which you have to ask for and confirm in a dialog that lists what is erased. See [[Trouble codes]].

## No network

There are no accounts, no telemetry, no analytics and no network calls. The route map draws no map tiles. Logs stay on the device until you share them or turn on the copy to a folder.

## What a log contains

- **The VIN**, which identifies your car and, through public records in many places, you.
- **Your route**, if **Record GPS position** was on. It is off by default.
- The adapter's Bluetooth address and name.
- The time of the drive.

Think before posting a log publicly or sending it to a service. To share one for a bug report, record a session with GPS off, and remove the `vin` line if you prefer; the rest of the log still reads correctly.

## While driving

Set up before you move. Watching a chart or typing a mark while driving is as distracting as any other use of a phone; have a passenger do it, or review the log afterwards. That is what the log is for.

## No warranty

Hangar 18 is free software provided as is. Diagnostic conclusions drawn from a log, by you or by an assistant, are hypotheses until checked on the car.
