# Changelog

## v1.1.1 — 28 December 2026

Published as the [latest stable release](https://github.com/lukejanicke/download/releases/tag/v1.1.1).

- Make Black Monk Staff the main item name, matching the game data. Black Monk Stave remains available as an alias.
- Call quality 1 Normal instead of Common, matching the game. Accepted values and filenames are unchanged.

## v1.1.0 — 16 November 2026

Published as [v1.1.0](https://github.com/lukejanicke/download/releases/tag/v1.1.0).

- Add Firewing Drake Egg and Tame Firewing Drake to the catalogue alongside the existing Firewing Drake mount. All three accept tier 8, enchantment 0 and normal quality; tier may be omitted.
- Accept enchantment 0 for Waystone (Large Group) at tiers 6–8 and use it when enchantment is omitted, matching the other dungeon-map families. Existing explicit levels 1–4 are unchanged. Successful zero-enchantment rendering still depends on Albion's Render Service.

## v1.0.0

First versioned release of the existing downloader.

- Download Albion Online item and spell icons by curated names, aliases or spell IDs.
- Use command, silent interactive or batch-file modes, including terminal selection of spell variants.
- Install or update on macOS/Linux and Windows using matching runtime and catalogue files.
- Add `download --version` and install from version-pinned GitHub release assets.

Verification results and platform limitations are recorded in `RELEASES.md`.
