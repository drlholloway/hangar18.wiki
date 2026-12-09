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

Recording with the screen off, or with another app in front, is confirmed over classic Bluetooth. If your adapter shows up twice in the list, use its **Classic** entry: the one session recorded over Bluetooth LE lost its connection after a few minutes. If it still stops, exclude Hangar 18 from battery optimization in Android's settings, and send the log: from 0.2.3 it records when the app went to the background.

## A session shows "no end record"

The app was closed or killed mid-session. The log is complete up to its last second and reads normally.

## A value looks wrong

Compare it with the raw reply in the log (`rx`). If the decoding is wrong, [open an issue](https://github.com/drlholloway/hangar18/issues) with those raw lines; they become the test case for the fix, and old logs can be re-decoded.

## Manufacturer values never appear

- They apply from the session after you save them.
- Check the log's events for "stopped asking for …": the car did not answer that identifier.
- A definition with a `header` needs a CAN car, and an address of the width the car uses (three hex digits on most).

## The app updated but will not install

Releases up to 0.2.3 were signed with a development key and 0.2.4 onward with the permanent one, and builds signed with different keys cannot replace each other. Copy your logs off first (**Settings → Logs → copy all to Documents**), because uninstalling removes the app's own folder and your settings. Then uninstall the old copy and install the new one. This is needed once.

## Reporting a problem

Open an [issue](https://github.com/drlholloway/hangar18/issues) with the app version (Settings → About), the phone, the adapter and the car. A log helps most; read [[Privacy and safety]] before attaching one.
