# Adapters

Hangar 18 talks to ELM327-style adapters: the small dongles that plug into the diagnostic port and present the car as a text command line.

## Connections

| Connection | Android | macOS |
| --- | --- | --- |
| Classic Bluetooth | yes (pair in system settings first) | yes, as a serial port once paired |
| Bluetooth LE | yes | yes |
| USB cable | no | yes, as a serial port |
| Wi-Fi adapters | no | no |

## What has actually been tested

- **Veepeak classic Bluetooth adapter on Android, 2014 Subaru Forester:** a 16-minute drive, 11,571 requests, no link errors, 84 ms mean reply.
- The same adapter over Bluetooth LE connected and recorded, but lost the link after about four minutes; the cause is not known. When an adapter appears under both kinds, the app lists the Classic entry first.
- The Mac's serial route has only been tested against simulations. Reports are welcome.

## Choosing one

- Buy a known brand (Veepeak, OBDLink, BAFX, Vgate). The cheapest clones often claim "ELM327 v2.1", implement only part of the command set and drop bytes. The app works around the common shortcomings but cannot fix a bad radio.
- If you use an iPhone as well, note that iOS cannot use classic Bluetooth adapters; get a Bluetooth LE one. (Hangar 18 does not run on iOS yet.)
- Faster adapters matter: sample rate is set almost entirely by how quickly the adapter answers.

## Do not leave it plugged in

Many adapters draw power with the ignition off and will flatten a battery over days or weeks. Some stay discoverable to anyone nearby. Unplug it when you are not recording.
