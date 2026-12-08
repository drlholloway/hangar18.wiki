# Garage

**Settings → Garage** holds your saved cars. Each car keeps its own:

- signals to record, and whether to ask for several per request;
- [[Manufacturer data]] definitions, and the "List what the car offers" switch;
- chart lanes.

Units, theme, GPS and the log settings are shared by all cars.

<img src="https://raw.githubusercontent.com/drlholloway/hangar18/main/docs/screenshots/garage.png" width="260">

## How a car is chosen

- The selected car is the one Settings edits.
- When you connect, the app reads the VIN. If a saved car has that VIN it is selected for that session, with its settings in place before recording begins.
- A car with no VIN yet takes the VIN of the first real car it connects to. The demo car's VIN is never adopted.
- If the connected car is not saved, the Vehicle tab says so and the garage offers **Add it**. Until then it uses the selected car's settings.

## Cars the app knows

Some cars come with defaults. The first time one connects, its entry is given the manufacturer data for that model and any settings known to work on it, and a proper name if it was still called "My car". So far that is one car: the [[2014 Subaru Forester 2.5]].

This happens once per car. Definitions you wrote yourself are not replaced, and anything you change afterwards stays as you set it.

## Editing

Tap the pencil to change a car's name, notes or VIN, or to remove it. The garage always keeps at least one car.

The car's name is written into each log, and shown in the session view.
