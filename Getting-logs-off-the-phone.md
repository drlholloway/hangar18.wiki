# Getting logs off the phone

The app makes no network calls, so logs move as files. Pick whichever suits.

## Share

Open a session and tap **Share log**. Android's share sheet sends the file to whatever you choose: email, a messaging app, a cloud drive.

## Copy to Documents

By default Android keeps logs in the app's own folder, which file managers and other apps cannot see on recent Android versions.

**Settings → Logs → Copy logs to Documents/Hangar18** puts a copy of each finished log in the phone's shared Documents folder. **Copy every log there now** does the same for the ones you already have. No storage permission is needed.

From there:

- **A sync app you already use** (Syncthing, a cloud drive's folder sync) can watch `Documents/Hangar18` and deliver logs to your computer on its own.
- **USB cable:** the folder shows up when the phone is connected for file transfer.
- **adb**, from a checkout of the repository with USB debugging on: `just pull-logs` copies the folder to `~/Documents/Hangar18`.

This feature is new and has had little testing on real phones. If a copied file arrives with a changed name, please report it.

## On the Mac

**Settings → Logs → Bring logs in from a folder**: choose the folder the phone's logs arrive in. The **Sessions** tab then has **Bring in new logs**, which copies anything new into the app's sessions folder (`~/Documents/Hangar18`). A log that was copied while still recording is replaced by the longer, finished one.

## Why not sync through a server?

A log contains your VIN, and your route if GPS was on. Syncing through an account would put those on someone's server and add credentials and network code to an app that has neither. A folder leaves the choice of where logs go with you.
