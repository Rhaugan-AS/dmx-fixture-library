# Adding or fixing a fixture

Thank you! Every fixture added here shows up in the DMX Dip Calculator app the next
time someone updates their library.

## The quick way: in the browser, no git needed

1. Find the manufacturer's folder under [`fixtures/`](fixtures). If there is none,
   you will make one in step 3.
2. To **fix** a fixture: open its file, click the pencil icon, change it.
3. To **add** a fixture: in the manufacturer's folder click **Add file → Create new file**.
   Name it `<model>.json` in lowercase with hyphens, for example `maverick-storm-1-wash.json`.
   For a new manufacturer, type `fixtures/<manufacturer>/<model>.json` as the name; the
   slash makes the folder.
4. Paste this and fill it in:

   ```json
   {
     "name": "Maverick Storm 1 Wash",
     "brand": "Chauvet Professional",
     "category": "Moving Head",
     "modes": [
       { "name": "Standard", "channels": 26 },
       { "name": "Extended", "channels": 34 }
     ],
     "source": "community"
   }
   ```

   That is enough. If you have the manual open, adding more helps everyone: the
   channel names of each mode (`channelNames`), weight, power and the other fields in
   the [format table](README.md#format), and links to the manual and product page.

5. Click **Commit changes → Propose changes**, then **Create pull request**. GitHub
   makes a copy (a fork) for you on the way. That is expected.
6. In the pull request, paste a link to the **user manual** (or the manufacturer's DMX
   chart) where the channel counts can be checked. Without one we cannot merge it.

## The git way

Fork, add or change files under `fixtures/`, and open a pull request into `dev`.
One pull request may hold many fixtures.

## Rules

- **Channel counts come from the manual**, not from memory or a console library. List
  every mode the manual lists, in the manual's order, with the manual's names.
- **Brand:** write it exactly like the other files in the same folder
  (`Chauvet Professional`, not `Chauvet Pro`). The folder name is the brand in lowercase
  with hyphens.
- **Name:** the model name only, without the brand (`MegaPointe`, not `Robe MegaPointe`).
- **One file per model.** Versions with different DMX charts (for example an IP65
  version with extra channels) get their own file.
- **Category**, if you set one, is one of: `Barrel Scanner`, `Blinder`, `Color Changer`,
  `Dimmer`, `Effect`, `Fan`, `Flower`, `Hazer`, `Laser`, `Matrix`, `Moving Head`,
  `Other`, `Pixel Bar`, `Scanner`, `Smoke`, `Stand`, `Strobe`.
- **Pictures:** only links to pictures on the manufacturer's own website, in `images`.
  Never add image files, and never link to shops, forums or image hosts.
- **channelNames** must have exactly as many names as `channels`, in the manual's
  order. Use the manual's wording, short (`Pan fine`, `Dimmer`, `Color wheel`).
- Keep `"source": "community"`. Imports from Open Fixture Library and QLC+ never
  overwrite or delete a `community` file.
- **Fixing an imported fixture** (`"source": "ofl"` or `"qlcplus"`): change `source` to
  `community` in the same edit, or the next import puts the old values back. Even
  better, also send the fix upstream to
  [Open Fixture Library](https://open-fixture-library.org) or
  [QLC+](https://github.com/mcallegari/qlcplus), so everyone gets it.

By opening a pull request you agree that your contribution is published under the MIT
License of this repository.

## What happens next

A maintainer checks the channel counts against the manual and merges into `dev`. `dev`
goes to `main` in batches, and from `main` the fixture reaches the app.
