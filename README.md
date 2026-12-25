# DMX Fixture Library

An open library of DMX fixtures: each fixture's name, manufacturer, category and
modes, with the number of DMX channels each mode takes. That is all a patch needs to
work out addresses, so that is all it holds. No channel functions, no photometrics.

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

One file per fixture at `fixtures/<brand>/<fixture>.json`:

```json
{
  "name": "Robin 600E Spot",
  "brand": "Robe",
  "category": "Moving Head",
  "modes": [
    { "name": "32ch", "channels": 32 },
    { "name": "25ch", "channels": 25 }
  ],
  "source": "ofl"
}
```

| Field | Required | Rules |
|---|---|---|
| `name` | yes | The model name as the manufacturer writes it, at most 80 characters |
| `brand` | yes | The manufacturer, written the same way as the other files in the folder |
| `category` | no | One of the categories listed in [CONTRIBUTING.md](CONTRIBUTING.md) |
| `modes` | yes | At least one. `name` as in the manual (for example `"Extended"` or `"16ch"`), `channels` a whole number from 1 to 512 |
| `source` | no | `ofl`, `qlcplus` or `community`. Leave it as `community` for your own additions |

Folder and file names are lowercase letters, digits and hyphens (`chauvet-professional/maverick-storm-1-wash.json`).
A file that breaks these rules is skipped by the app; the rest of the library still loads.

## Using it in your own project

Download `https://github.com/Rhaugan-AS/dmx-fixture-library/archive/refs/heads/main.zip`
and read `fixtures/*/*.json`. Ignore fields you do not know, so new fields can be added
later without breaking you. Please keep the [NOTICE](NOTICE).

## Licence

MIT for this repository ([LICENSE](LICENSE)). Imported data stays under its own
licence, listed in [NOTICE](NOTICE).
