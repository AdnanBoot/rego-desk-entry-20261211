# spec-rego Desk Entry

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/desk-spec-rego-20261211)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![make.fun referral](https://img.shields.io/badge/make.fun-referral-green)](https://make.fun/?ref=26nwh9gf)

This repository is an entry for the **spec-rego** desk round (Rego in JavaScript) on [make.fun](https://make.fun/bounty/desk-spec-rego-20261211).

## How the Desk Round Works

- **168-hour round:** The campaign runs over a 168-hour (7-day) window on the make.fun campaign desk.
- **Leaves and points:** Work on the campaign desk is broken down into discrete **leaves**. Points are earned from **credited leaves** built and accepted during the round.
- **First leaf group (`G01`) pipeline:** `G01` is the opening leaf group in the desk pipeline. It establishes the initial set of foundational leaves for the `spec-rego` entry before later leaf groups build on top of it.

## What `DESK.json` Does

`DESK.json` is the desk entry manifest that registers this repository with the make.fun campaign desk:

```json
{
  "schema": "makefun/desk-entry/v1",
  "campaign": "spec-rego"
}
```

- **`schema`**: Declares the manifest format (`makefun/desk-entry/v1`) so the campaign desk can parse the entry metadata.
- **`campaign`**: Binds this repository to the `spec-rego` desk round.

## Repository Contents

- `DESK.json` — Desk entry manifest (`makefun/desk-entry/v1`) for `spec-rego`.
- `README.md` — Entry overview, desk round mechanics, and manifest documentation.
- `LICENSE` — MIT License.

## License

Licensed under the [MIT License](LICENSE).
