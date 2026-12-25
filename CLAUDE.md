# DMX Fixture Library

Public data repo: one JSON file per DMX fixture under `fixtures/`, read by the DMX Dip
Calculator iOS app from `main`. The format is in `README.md`, the contributor rules in
`CONTRIBUTING.md`. English everywhere.

- **Public.** Never commit secrets, internal links, customer names or personal data.
  Commit with the GitHub noreply address that is set in this checkout's git config.
- **No scripts, no CI, no build step here.** The importer lives in the private app repo
  (`scripts/fixture-library-import.py` in `dmx-dip-calculator`).
- `dev` is the trunk and the default branch (contributor PRs land there). `main` is what
  the app downloads: change it only through a PR from `dev`, merged by a human.
- Files with `"source": "community"` are never overwritten or deleted by imports.
- Reviewing a contributor PR: check the channel counts against the linked manual, the
  brand spelling against the folder, and that the JSON matches the format.
