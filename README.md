# RimManager

A mod manager for [RimWorld](https://rimworldgame.com/) on Windows — a modern
replacement for [RimPy Mod Manager](https://github.com/rimpy-custom/RimPy),
which has been unmaintained since 2022.

Download the latest build from the [Releases](../../releases) page.

## Why

RimPy pulled mod metadata by scraping the Steam Workshop's HTML page. When
Valve redesigned that page, downloading new mods broke, and the project's
author has been gone since April 2023. RimManager talks to the Steam WebAPI
directly instead, so a page redesign cannot break it the same way.

## Features

- **Mod list** — active/inactive columns, drag-and-drop reordering, search,
  multi-select, and problem markers for missing dependencies, incompatibilities,
  and version mismatches.
- **Dependency-aware sorting** — topological sort from each mod's declared
  dependencies, plus the community rules database used by RimSort, with cycle
  detection that reports the exact loop instead of silently dropping mods.
- **SteamCMD downloads** — automatic setup, a queue with per-mod progress,
  and update detection that compares installed mods against the Workshop.
- **Built-in catalog** — search and browse the Workshop without leaving the
  app, including full mod descriptions, screenshot galleries, and author
  info pulled from the Steam WebAPI.
- **Modpacks** — save and share a mod list (contents, order, and load-order
  rules) as a single portable file.
- **Log analyzer** — parses `Player.log`, counts exceptions and warnings, and
  matches stack traces back to the mods that caused them.
- **Light and dark themes**, English and Ukrainian localization.

RimManager only manages mods — it does not download or bundle any RimWorld
game files or paid content.

## Download

Two builds are published on the [Releases](../../releases) page for every
version:

| File | Use it when... |
|---|---|
| `RimManager-<version>-setup.exe` | you want a normal Windows install (Start Menu entry, uninstaller). |
| `RimManager-<version>-portable.exe` | you want a single file you can run from anywhere without installing. |

Windows SmartScreen may warn that the app is from an unrecognized publisher —
the installer isn't code-signed. Choose **More info → Run anyway**.

## Requirements

- Windows 10 or later
- A RimWorld installation (Steam or GOG)
- A free [Steam Web API key](https://steamcommunity.com/dev/apikey) — only
  needed for the built-in catalog; downloading and updating mods works
  without one

## Credits

- Community sorting rules from the
  [RimSort Community Rules Database](https://github.com/RimSort/Community-Rules-Database).
- Architectural decisions around SteamCMD and mod sorting are informed by
  [RimSort](https://github.com/RimSort/RimSort), an actively maintained
  open-source mod manager.

## License

[MIT](LICENSE)
