# DMX Fixture Library

An open library of DMX fixtures: each fixture's name, manufacturer, category and modes
with their channel counts, and where known the DMX chart of every mode, physical specs
(weight, power, size, connectors, light source, lens), links to the manual and product
page, RDM IDs and links to the manufacturer's pictures.

It is the fixture library of the **DMX Dip Calculator** app for iPhone, which downloads
it from this repository's `main` branch. Anyone else is welcome to use it too.

## Where the fixtures come from

| `source` | From | Licence |
|---|---|---|
| `ofl` | [Open Fixture Library](https://open-fixture-library.org) | MIT |
| `qlcplus` | [QLC+](https://www.qlcplus.org) fixture definitions | Apache 2.0 |
| `community` | Added here by people like you | MIT |

The upstream fixtures are re-imported from time to time, so new fixtures in Open
Fixture Library and QLC+ show up here too. Where both have the same fixture, the Open
Fixture Library one is kept. See [NOTICE](NOTICE) for the attributions.

## Missing a fixture, or found a wrong channel count?

Add it or fix it. It is one small file and needs no tools: see
[CONTRIBUTING.md](CONTRIBUTING.md). If you cannot do that, open an issue with the
manufacturer, model, a link to the user manual and the modes you need.

## Format

One file per fixture at `fixtures/<brand>/<fixture>.json`. Only `name`, `brand` and
`modes` (with `name` and `channels`) are required. Everything else is reference data
that the app shows on the fixture's page when it is there.

```json
{
  "name": "Robin 600E Spot",
  "brand": "Robe",
  "category": "Moving Head",
  "modes": [
    {
      "name": "Mode 3",
      "channels": 23,
      "channelNames": ["Pan", "Pan fine", "Tilt", "..."]
    }
  ],
  "physical": {
    "dimensions": [400, 650, 300],
    "weight": 26.6,
    "power": 1000,
    "dmxConnector": "5-pin",
    "powerConnectors": ["powerCON TRUE1 in", "powerCON TRUE1 out"],
    "bulb": { "type": "LED", "colorTemperature": 6500, "lumens": 20000 },
    "lens": { "name": "PC", "degrees": [5, 50] },
    "panMax": 540,
    "tiltMax": 280
  },
  "links": {
    "manual": ["https://..."],
    "productPage": ["https://..."],
    "video": ["https://..."]
  },
  "images": ["https://www.manufacturer.example/images/product.jpg"],
  "rdm": { "manufacturerId": 21075, "modelId": 1 },
  "source": "ofl"
}
```

| Field | Rules |
|---|---|
| `name` | Required. The model name as the manufacturer writes it, without the brand, at most 80 characters |
| `brand` | Required. The manufacturer, written the same way as the other files in the folder |
| `category` | One of the categories listed in [CONTRIBUTING.md](CONTRIBUTING.md) |
| `modes` | Required, at least one. `name` as in the manual, `channels` a whole number from 1 to 512 |
| `modes[].channelNames` | The DMX chart: one name per channel, in order, at most 40 characters each. Must have exactly `channels` entries |
| `physical.dimensions` | `[width, height, depth]` in millimetres |
| `physical.weight` | Kilograms |
| `physical.power` | Maximum power draw in watts |
| `physical.dmxConnector`, `powerConnectors` | As the manual names them, for example `"5-pin"`, `"powerCON TRUE1 in"` |
| `physical.bulb` | `type` (`"LED"`, `"MSD 600"`), `colorTemperature` in kelvin, `lumens` |
| `physical.lens` | `name` and `degrees` `[min, max]` (the same number twice for a fixed beam) |
| `physical.panMax`, `tiltMax` | Degrees |
| `links` | `manual`, `productPage`, `video`, `other`: lists of `https://` links, at most 10 each |
| `images` | Up to 5 `https://` links to pictures **on the manufacturer's own website**. Never add image files to this repository |
| `rdm` | `manufacturerId` and `modelId`, as whole numbers (0 to 65535) |
| `source` | `ofl`, `qlcplus` or `community`. Use `community` for your own additions |

Folder and file names are lowercase letters, digits and hyphens (`chauvet-professional/maverick-storm-1-wash.json`).
A field that breaks these rules is ignored by the app; a file without a valid name,
brand or mode is skipped, and the rest of the library still loads.

## Using it in your own project

Download `https://github.com/Rhaugan-AS/dmx-fixture-library/archive/refs/heads/main.zip`
and read `fixtures/*/*.json`. Ignore fields you do not know, so new fields can be added
later without breaking you. Please keep the [NOTICE](NOTICE).

## Licence

MIT for this repository ([LICENSE](LICENSE)). Imported data stays under its own
licence, listed in [NOTICE](NOTICE).
