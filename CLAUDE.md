# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Sonnendeck is a Home Assistant Lovelace custom card, distributed through HACS as a `plugin`. It draws a household's energy flow (PV, storage, grid, house load, wall charger/car) as an isometric picture with an animated SVG overlay. It auto-detects sensors from an `anker_solix` system device, and every role can be overridden by hand.

## Commands

```bash
npm install       # TypeScript is the only dependency
npm run build     # tsc, then tools/bundle.mjs -> dist/sonnendeck-card.js
npm run watch     # tsc --watch (does NOT run the bundle step, so dist/art.js stays separate)
npm run lint      # type check only (tsc --noEmit); strict, noUnusedLocals
npm run art       # re-embed art/*.webp into src/art.ts after changing a picture
```

There are no tests. To check a change visually, serve the repo root over HTTP (e.g. `python3 -m http.server`) and open `proto/preview.html`. It mocks `hass` and accepts these query params: `?n=1..4` (number of systems), `?dock`, `?noev`, `?idle`, `?dark`, `?sun=above_horizon|below_horizon`, `?export`, `?nogrid`, `?tap`, `?sheet=solar|grid|storage|home`, `?details=all`.

## Build constraints that matter

- **`dist/sonnendeck-card.js` is committed** and is what HACS ships. CI fails a PR when `git diff -- dist` is non-empty after `npm run build`, so always rebuild and commit `dist/` together with any `src/` change.
- **No runtime dependencies on purpose.** No Lit, no bundler. Home Assistant loads exactly one URL. `tools/bundle.mjs` just puts `dist/art.js` in front of `dist/sonnendeck-card.js` and deletes `art.js`. Because of that, `src/art.ts` is a plain script with a global `ART` constant and no exports. Keep it that way.
- `src/art.ts` is generated and is mostly base64. Don't edit it or read it in full. Regenerate it with `npm run art`.
- **Version** lives in two places: `package.json` `version` and `CARD_VERSION` in `src/sonnendeck-card.ts`. Bump both together.
- `hacs.json` pins the minimum Home Assistant version (`2024.8.0`).

## Architecture (all in `src/sonnendeck-card.ts`)

The file is split into sections by banner comments. The main pieces:

- **Config types** (`SonnendeckCardConfig`, `SystemConfig`, `EntityMap`/`EntityRole`, `HouseMeter`, `WallboxConfig`, `CornerConfig`). A config is either a single system (top-level `device`/`entities`) or a `systems: [...]` array. `setConfig` normalises both into `this._systems`.
- **Entity discovery**: for a system's `device` id, the card collects the sensors of that device and its child devices from `hass.entities`. It then assigns them to roles, first by `translation_key` (`KEY_MATCH`, `EV_KEYS`, best match first, keys come from the `anker_solix` integration's `en.json`) and then by entity_id substrings as a fallback (`ID_MATCH`). Results are cached in `_discovered`, and the cache is cleared whenever the `hass.entities` registry object changes. That is how hardware added later (a second solarbank, a Power Dock) shows up without a config change. Entities set by hand always win over discovered ones.
- **Rendering model**: `_render()` runs on every relevant `hass` update (`_statesChanged` filters out the rest). It only rebuilds the DOM via `_build()` when the scene *shape* changes (`_builtKey` = panels:units:ev:evOnDock). Otherwise it patches text, CSS variables and classes on the elements cached in `this._els`. Tap targets are SVG `<g>` elements with `data-tap` / `data-unit` / `data-pv`.
- **Scene geometry**: the scene is WebP pictures (from `ART`) with SVG drawn on top. `PLACE`/`at()` map picture coordinates into the 960-wide viewBox. `ROOF`/`roofAt()` place PV modules on the roof quad with affine matrices. Devices hang along the foot line `baseY(x)` (`slotPitch`, `slotX`, `CONN_X`, `wallboxBox()`). The `flow*()` functions build the animated cable paths. `sceneMarkup()` puts it all together. The house picture switches between day/night and garage closed/car (`HOUSE_LAYERS`), following `sun.sun`.
- **House load is calculated**, not read directly, when systems are combined with a house meter (`_readHouse`, `_acOf`). Wall-charger power is subtracted, because the car does not count as house load. The README sections "How detection works" and "The house load is calculated" explain the intended semantics. Read them before changing the energy math.
- **Detail sheet / details card**: `detailsHtml(view)` renders the breakdown behind each corner readout (solar/grid/storage/home). `SonnendeckDetails` (`custom:sonnendeck-details`) wraps a headless `SonnendeckCard` instance and reuses `detailsHtml`, which makes it suitable for pop-ups.
- **Editor**: `SonnendeckCardEditor` builds its form from `ha-form`-style schemas (`SYSTEM_SCHEMA`, `globalSchema`), with labels and helper texts in `LABELS`/`HELPERS`.
- **i18n**: German and English only. Card strings are in `STRINGS` (`t(lang, key)`, where any language starting with `de` gets German and everything else gets English). Editor strings are in `LABELS`/`HELPERS`. Add new strings to both languages.
- **Registration**: the file defines `sonnendeck-card`, `sonnendeck-details` and `sonnendeck-card-editor`, plus the legacy tag `anker-solix-flow-card` as an alias. That alias keeps existing dashboards working, so don't remove it.

## Docs

The README exists in two languages: `README.md` (English) and `README.de.md` (German). When you change user-facing options or behaviour, update both. `examples/lovelace.yaml` holds example configs. The project is independent of Anker, so keep the trademark disclaimer.
