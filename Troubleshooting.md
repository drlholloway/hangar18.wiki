# Troubleshooting

## The adapter is not in the list

- **Classic Bluetooth:** it must be paired in Android's Bluetooth settings first. It will not appear by scanning alone.
- Check that the app has Bluetooth permission (Android settings → Apps → Hangar 18 → Permissions → Nearby devices).
- The adapter's light should be on. Some switch off after a while with the ignition off; unplug and replug it.
- Only one app can hold the adapter. Close any other OBD app.

## It connects, then says the car is not answering

- The ignition must be on (engine running, or the position that lights the dashboard).
- The app keeps retrying; turning the ignition on is enough.
- A few cars need the engine running before the computers answer.

## Values update slowly

That is the adapter's reply time multiplied by the number of values. See **Sample rate** in [[Recording a drive]]: turn on **Several values per request**, or record fewer signals.

## Recording stopped when the screen went off

Keep **Keep the screen on while connected** turned on, and exclude Hangar 18 from battery optimization in Android's settings. Background recording is not yet confirmed on all phones.

## A session shows "no end record"

The app was closed or killed mid-session. The log is complete up to its last second and reads normally.

## A value looks wrong

Compare it with the raw reply in the log (`rx`). If the decoding is wrong, [open an issue](https://github.com/drlholloway/hangar18/issues) with those raw lines; they become the test case for the fix, and old logs can be re-decoded.

## Manufacturer values never appear

- They apply from the session after you save them.
- Check the log's events for "stopped asking for …": the car did not answer that identifier.
- A definition with a `header` needs a CAN car, and an address of the width the car uses (three hex digits on most).

## The app updated but will not install

Builds signed with a different key cannot replace each other. Uninstall the old copy first; share or copy your logs before you do, because uninstalling removes the app's own folder.

## Reporting a problem

Open an [issue](https://github.com/drlholloway/hangar18/issues) with the app version (Settings → About), the phone, the adapter and the car. A log helps most; read [[Privacy and safety]] before attaching one.
