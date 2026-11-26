# Porting Toolkit Marketplace

The community index of [Porting Toolkit](https://github.com/Hallel133/Porting-Toolkit)
game ports, plugins and SDKs. Porting Toolkit reads [`index.json`](index.json)
from this repository (Marketplace tab, `ptk market list`).

## Runtime plugins from Porting Toolkit

`plugins/` holds the export plugins that run classic games on open-source
runtimes (ScummVM, UZDoom, vkQuake, GemRB, OpenMW, Ikemen GO...). Their
source is in [marketplace/plugins](https://github.com/Hallel133/Porting-Toolkit/tree/main/marketplace/plugins);
the zips here are built from it with `tools/build_marketplace.py`. A plugin
downloads its runtime (an official release, SHA-256 checked) only when you
export, and never includes any game.

## Publish yours

1. Create it: a game port is a project (`ptk import <your build>`, then
   `ptk art --poster cover.png -p my-port` and `ptk pack my-port`); or
   `ptk sdk new my-sdk`, or `ptk plugin new my-plugin --kind export`.
2. Publish it in one step: `ptk market submit my-sdk` (a game port also
   needs `--store https://...`). With the GitHub CLI signed in, it packages
   it, uploads the file to a GitHub release of your fork of this repository,
   adds the entry to `index.json` on a branch and opens a pull request here.
   `--dry-run` shows what it would do. In the app: Marketplace → Publish.
3. By hand instead: `ptk publish my-sdk` writes the zip and prints the
   entry; upload the zip, put its URL in `download`, and open a pull
   request adding the entry to `entries` in `index.json`.

Maintainers check the entry and the package, then merge. Reviewed entries
get `"reviewed": true` and a ✔ in the app.

## Entry format

```json
{
  "id": "nova",
  "name": "NoVA SDK",
  "kind": "sdk",
  "version": "0.1.0",
  "description": "Adds NoVA boards and their exporter.",
  "author": "your name",
  "license": "MIT",
  "homepage": "https://github.com/you/nova-sdk",
  "download": "https://github.com/you/nova-sdk/releases/download/v0.1.0/nova-0.1.0.zip",
  "sha256": "64 hex characters, printed by ptk publish",
  "reviewed": false,
  "engines": [],
  "targets": ["nova-device"]
}
```

`kind` is `plugin`, `sdk` or `project` (a game port). Game ports also have
`game` (the title), `poster` (https URL of the image), `store` (https URL
of a page where players get the game) and `fingerprint` (a few of the game's
files as `path`, `size` and `sha256`, so players can check their copy before
downloading; hashes only). A port never contains the game:
players need their own copy, which the port checks by SHA-256. `download` must be an `https://` URL.
Full details: [docs/marketplace.md](https://github.com/Hallel133/Porting-Toolkit/blob/main/docs/marketplace.md).

## Rules

- **Never** list game files, extracted assets, decompiled game code, keys or
  links to pirated copies. Porting Toolkit is a tool: players bring their own
  game. See [docs/legal.md](https://github.com/Hallel133/Porting-Toolkit/blob/main/docs/legal.md).
- Only publish work you may share under the license you declare.
- Plugins are Python code that can do anything the user's account can.
  Declare the permissions you need, and keep them narrow.
