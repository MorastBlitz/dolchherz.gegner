# dolchherz.gegner

[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

English · [Deutsch](README.de.md)

A Daggerheart™ Compatible plugin for [Obsidian](https://obsidian.md): stat blocks for adversaries and environments that game
masters can search, insert, roll from and track during a session. **The interface, the field names and all game
data are in German.**

**Unofficial fan project**, not affiliated with or endorsed by Critical Role, Darrington Press or Pegasus Spiele. It is a German
adaptation of [BeastVault](https://github.com/ly0va/beastvault) by Lev Potomkin.

## What you need

| | |
| --- | --- |
| **Obsidian** | Version 1.9.14 or later |
| **Language** | German. For English stat blocks, use [BeastVault](https://github.com/ly0va/beastvault). |
| **Game data** | Included: 129 adversaries and 19 environments from the German translation of the SRD |

## Installation

1. In your vault, create the folder `.obsidian/plugins/dolchherz.gegner`.
2. Copy `main.js`, `manifest.json` and `styles.css` from the
   [latest release](https://github.com/MorastBlitz/dolchherz.gegner/releases/latest) into it.
3. Restart Obsidian if it was open.
4. Enable **dolchherz.gegner** under Settings → Community plugins.

To update, replace the three files. Your marked values and settings are in `data.json` in the same folder, so leave that file alone.

## First steps

1. Open a note and press `Ctrl/Cmd+P`.
2. Choose „Einfügen aus Bibliothek: Gegner\*in“ (adversary) or „Einfügen aus Bibliothek: Schauplatz“ (environment).
3. Search by name, type or description and press Enter.

The plugin inserts a `dolchherz` code block and shows it as a stat block. The crossed swords in the ribbon offer the same commands.

| Click on | Effect |
| --- | --- |
| Attack modifier or damage dice | Rolls the dice |
| Threshold button | Marks the hit points; Alt+click clears them again |
| − / + in the footer | Number of copies, each with its own hit points and conditions |

You can also write your own stat blocks. The [manual](docs/manual.md) explains the format and every field.

## What it does

- Tracks hit points, stress, uses and countdowns, and remembers them after you close Obsidian
- Tracks conditions: the three standard ones plus your own, each of which can be marked as temporary
- Adds up the battle points of the current note in the status bar, with the budget and the six adjustments from the SRD
- Loads your own stat blocks from a folder in the vault (JSON, YAML or Markdown)
- Reads `daggerheart` code blocks with English field names ([details](docs/manual.md#english-stat-blocks))
- Marks Fear features and shows the size of hordes
- Can point out values that differ from the SRD guidelines for the tier

## Documentation

| | English | Deutsch |
| --- | --- | --- |
| Using the plugin: stat block format, fields, own library, settings | [Manual](docs/manual.md) | [Handbuch](docs/handbuch.md) |
| Working on the plugin: building, checks, new card types, data | [Development](docs/development.md) | [Entwicklung](docs/entwicklung.md) |

The settings page of the plugin links to this repository, the German manual and the license.

## Status

Adversaries and environments are finished. The repository also holds the German data for ancestries, communities, domain cards,
classes, subclasses, weapons, armor, consumables and loot, but the plugin does not show them yet. The
[development notes](docs/development.md#data) list what is there.

## Credits

- [BeastVault](https://github.com/ly0va/beastvault) by Lev Potomkin (MIT) is the plugin this one is based on.
- [DaggerForge](https://github.com/Torutu/daggerforge) influenced the architecture.
- [daggerheart-srd](https://github.com/seansbox/daggerheart-srd) by seansbox is the Markdown edition of the SRD behind the translation.
- [daggerheart-srd-ger](https://github.com/MorastBlitz/daggerheart-srd-ger) is the German translation the data comes from. It was
  made with AI tools and then edited and checked.

## License and legal

**Code:** [MIT License](LICENSE), © 2025 Lev Potomkin (BeastVault), © 2026 MorastBlitz (this version).

**Game content:** the MIT License does not cover the texts and values in `data/`, which are also built into `main.js`. For them:

> This product includes materials from the Daggerheart System Reference Document 1.0, © Critical Role, LLC. under the terms of
> the Darrington Press Community Gaming (DPCGL) License. More information can be found at <https://www.daggerheart.com>.

The license text is at <https://darringtonpress.com/license/>. Darrington Press is the creator of the original material. It has
been modified: seansbox converted it to Markdown; MorastBlitz translated it into German and turned it into data files.

Daggerheart™, Darrington Press™ and Critical Role™ are trademarks of their respective owners. They are used here only to describe
what the plugin is compatible with.
