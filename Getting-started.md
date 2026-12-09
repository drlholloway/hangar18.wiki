# Getting started

## Install

**Android:** on the phone, open the [latest release](https://github.com/drlholloway/hangar18/releases/latest) and download the `.apk` file. Open it; Android asks you to allow your browser to install apps. If you installed 0.2.3 or earlier, see **The app updated but will not install** in [[Troubleshooting]] before updating: it needs one uninstall.

**macOS:** there is no packaged download yet. See [[Building from source]].

## Try it without a car

Open **Settings** and turn on **Demo car**. A simulated car appears in the adapter list on the **Vehicle** tab. It has a lean bank 1, a stored P0171, and a misfire code that turns up after 45 seconds.

## Connect to a real car

1. Plug the adapter into the diagnostic port (under the dashboard, driver's side on most cars) and turn the ignition on.
2. **Classic Bluetooth adapters** (most cheap ones, and the Veepeak classic models): pair the adapter in Android's Bluetooth settings first. The PIN is usually 1234 or 0000. **Bluetooth LE adapters** need no pairing.
3. Open Hangar 18. The **Vehicle** tab lists adapters it can see. Tap yours.
4. Recording starts at once. The app sets up the adapter, reads the VIN, the supported values, the trouble codes and the freeze frame, then polls live data until you stop.
5. Tap **Stop and save** when you are done. The session is on the **Sessions** tab.

<img src="https://raw.githubusercontent.com/drlholloway/hangar18/main/docs/screenshots/adapters.png" width="260"> <img src="https://raw.githubusercontent.com/drlholloway/hangar18/main/docs/screenshots/vehicle.png" width="260">

The first time, Android asks for Bluetooth permission. It asks for location only if you turn on **Record GPS position**.

## The four tabs

| Tab | What it is for |
| --- | --- |
| **Vehicle** | Connect and disconnect, the car's identity, trouble codes, Clear codes |
| **Live** | Gauges or a chart of the values arriving now; mark a moment |
| **Sessions** | Saved logs: chart, route, summary, share, CSV |
| **Settings** | Units, GPS, the garage, signals to record, manufacturer data, logs |

Next: [[Recording a drive]].
