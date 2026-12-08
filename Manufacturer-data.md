# Manufacturer data

The OBD standard covers the emissions-related values every car must report. Cars know much more (transmission temperature, oil temperature, learned ignition timing, switch states), but which identifier holds what, which computer to ask, and how the bytes become a number differ by make and model. Hangar 18 treats those as data you supply: a small JSON file per car.

They are read with UDS service 22 (read data by identifier). They are only ever read.

## Adding definitions

**Settings → Manufacturer data**:

- paste the JSON, or **Load a file…**;
- **2014 Forester 2.5** loads the set that ships with the app (see [[2014 Subaru Forester 2.5]]);
- **Check and save** reports the first problem it finds, naming the entry.

Definitions belong to the selected car in the [[Garage]] and apply from the next session. Each value is read once at the start and then in rotation with the slow signals. A value the car never answers is dropped after a few tries.

## The format

```json
{"pids": [
  {"key": "trans_temp_c",
   "label": "Transmission fluid temperature",
   "unit": "°C",
   "header": "7E1",
   "did": "1017",
   "offset": 0, "length": 1,
   "scale": 1, "add": -50, "decimals": 0},

  {"key": "brake_switch",
   "label": "Brake switch",
   "header": "7E0",
   "did": "1121",
   "bit": 3,
   "values": {"0": "off", "1": "on"}}
]}
```

| Field | Meaning |
| --- | --- |
| `key` | The name in logs: lower-case letters, digits, underscores. Must not be a standard signal's key. |
| `label`, `unit` | What the app shows. Units `°C`, `km/h`, `kPa`, `km`, `m` are converted when US units are on. |
| `did` | The identifier, four hex digits. |
| `header` | The computer to ask: three hex digits on most cars (`7E0` engine, `7E1` transmission), or eight on cars with 29-bit addresses (`18DA10F1`). Leave it out to ask every computer. |
| `offset`, `length` | Where the value sits in the reply's data and how many bytes (1 to 4, big-endian). |
| `signed` | `true` if the raw value is two's complement. |
| `scale`, `add` | value = raw × scale + add. |
| `decimals` | Digits shown, 0 to 4. |
| `bit` or `mask` | Keep one bit (0 is the lowest) or several (`mask` in hex). |
| `values` | Names for raw values. With this the signal is text: it shows as a word and as a strip on the chart. |

## Finding identifiers

Good sources are owners' forums, published lists for apps such as Torque and ScanGauge, and service documentation. Check a new definition against something you can verify: a temperature against the coolant gauge on a cold morning, a switch by pressing it.

**List what the car offers** asks the engine and transmission computers which identifiers they have, then reads each once into the log, whether or not anything can decode it. This works on Subarus, which announce their identifiers in bitmaps; other makes may not answer. The raw replies are the starting point for working out an unknown one.

## Limits

- Addressing a single computer needs a CAN car (ISO 15765). Older protocols can only use definitions without a `header`.
- 29-bit addressing has been tested against a scripted adapter, not a real car.
- The start-of-session listing walks 11-bit modules only.
