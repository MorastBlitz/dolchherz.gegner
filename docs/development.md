# Development

English · [Deutsch](entwicklung.md) · [Back to the overview](../README.md)

Identifiers and code comments are in German.

## Building and checking

You need Node.js 22 (LTS "Jod", the version used in CI).

```sh
git clone https://github.com/MorastBlitz/dolchherz.gegner && cd dolchherz.gegner
npm ci
npm run build
npm run pruefen
```

| Command | Effect |
| --- | --- |
| `npm run dev` | Rebuilds `main.js` on every change |
| `npm run build` | Type check and finished `main.js` |
| `npm run pruefen` | Checks the data, card detection, battle points and dice parsing |

The check replaces Obsidian with a stub (`scripts/obsidian-stub.ts`), so it needs no running interface. It only reads
`data/gegner.json` and `data/schauplaetze.json`. It does not check how things look in Obsidian.

`node_modules` contains a program built for one operating system. Run `npm ci` again after switching between Windows, macOS and Linux.

## Structure

| Path | Contents |
| --- | --- |
| `src/main.ts` | Entry point: code blocks, commands, ribbon, status bar |
| `src/registry.ts` | Card registry and the `Kartendefinition` interface |
| `src/cards/` | One card type per file |
| `src/model/` | Reading and normalizing data, library |
| `src/regeln/` | Battle points, types, guideline values and conditions from the SRD |
| `src/ui/` | Rendering components, search, footer |
| `src/i18n.ts` | All interface texts; another language is one more object |
| `data/` | Data from the German SRD translation |
| `scripts/` | The check |

## Adding a card type

1. **Add a type** in `src/types.ts`, based on the shared fields, and include it in `Karte`.
2. **Write the card:** one file in `src/cards/` that implements `Kartendefinition`. Required are `art`, `bezeichnung`, `erkennen`,
   `lesen`, `untertitel`, `beschreibung` and `rendern`. Rendering components are in `src/ui/primitives.ts`.
3. **Register it** with one line in `src/cards/index.ts`.
4. **Include the data** if it should ship with the plugin: import it in `src/model/library.ts` and add a check in
   `scripts/pruefe-daten.ts`.

The insert command, menu entry and search then appear by themselves. Optional parts of the interface:

| Method or field | Effect |
| --- | --- |
| `anzahlbar` | Several copies per stat block |
| `kampfpunkttyp` | Counts towards battle points |
| `zustaende` | Conditions bar |
| `hinweise` | Check against guideline values |
| `vorlage` | Empty template and its command |

## Data

| Card type | File | Entries | In the plugin |
| --- | --- | --- | --- |
| Adversary | `data/gegner.json` | 129 | yes |
| Environment | `data/schauplaetze.json` | 19 | yes |
| Ancestry | `data/abstammungen.json` | 18 | planned |
| Community | `data/gemeinschaften.json` | 9 | planned |
| Domain card | `data/domaenen.json` | 189 | planned |
| Class | `data/klassen.json` | 9 | planned |
| Subclass | `data/subklassen.json` | 54 | planned |
| Weapon | `data/waffen.json` | 192 | planned |
| Armor | `data/ruestungen.json` | 34 | planned |
| Consumable | `data/verbrauchsgueter.json` | 60 | planned |
| Loot | `data/beute.json` | 60 | planned |

The planned data consists of card texts and table values that still have to be mapped to the model in `src/types.ts`. All data is
under the [license for the game content](../README.md#license-and-legal), not the MIT License.

## Differences from BeastVault

| Area | BeastVault | dolchherz.gegner |
| --- | --- | --- |
| Language | English | German: interface, commands, field names and data |
| Code block | `daggerheart` | `dolchherz`; `daggerheart` can still be read |
| Conditions | planned | Standard conditions and your own, also as temporary |
| Battle points | Total in the status bar | Also the budget and the six adjustments from the SRD |
| Guideline values | – | Note if values differ from those for the tier |
| Fantasy Statblocks | optional | Not included, so that other plugins' blocks cause no messages |
| Package manager | pnpm | npm |

## Release

1. Raise the version in `package.json`, `package-lock.json` and `manifest.json`, and add it to `versions.json` with the lowest
   supported Obsidian version.
2. Commit, then create and push a tag with exactly that version number and no leading `v`.
3. The `release.yml` workflow checks the versions, builds the plugin and creates the release as a **draft**. Add the description
   and publish it.
