# Manual

English · [Deutsch](handbuch.md) · [Back to the overview](../README.md)

The plugin's interface is in German. This manual gives the German labels in „…“ and explains them in English.

- [Commands](#commands)
- [Writing a stat block by hand](#writing-a-stat-block-by-hand)
- [Fields](#fields)
- [Using a stat block](#using-a-stat-block)
- [Conditions](#conditions)
- [Battle points](#battle-points)
- [Your own library](#your-own-library)
- [English stat blocks](#english-stat-blocks)
- [Settings](#settings)

## Commands

All commands are in the command palette (`Ctrl/Cmd+P`) and in the menu behind the crossed swords in the ribbon. It is worth
assigning a hotkey to the ones you use often.

| Command | Effect |
| --- | --- |
| „Einfügen aus Bibliothek: Gegner\*in / Schauplatz“ | Opens the search and inserts the adversary or environment you choose |
| „Vorlage einfügen: Gegner\*in / Schauplatz“ | Inserts an empty template, without the code block around it |
| „Bibliothek aktualisieren“ | Reads the folder with your own stat blocks again |
| „Markierten Kartenzustand zurücksetzen“ | Discards the marked values of **all** stat blocks, including number of copies and color |

## Writing a stat block by hand

A stat block is a code block with the language `dolchherz`. It contains YAML:

````markdown
```dolchherz
art: gegner
name: Arkane Söldnerin
rang: 1
typ: Anführer*in
beschreibung: Eine Söldnerin, die Schwertkunst und Magie kombiniert.
ziele_taktiken: Sprengen, befehlen, durchhalten
schwierigkeitsgrad: 14
schwellen: 8/14
tp: 6
stress: 3
angriff:
  bonus: "+3"
  waffe: Verstärktes Langschwert
  distanz: unmittelbar
  schaden: 1W8+4
  schadenstyp: phy/mag
erfahrung: Magisches Wissen +2
faehigkeiten:
  - name: Arkaner Stahl
    art: Passiv
    text: Der Schaden gilt als physischer und magischer Schaden.
```
````

And an environment:

````markdown
```dolchherz
art: schauplatz
name: Belebter Marktplatz
rang: 1
typ: Sozial
beschreibung: Das wirtschaftliche Herz der Siedlung.
anregungen: Billig kaufen und teuer verkaufen
schwierigkeitsgrad: 10
moegliche_gegner: Wachen, Maskierter Dieb, Händlerin
faehigkeiten:
  - name: Unerwarteter Fund
    art: Aktion
    text: Eine Händlerin hat etwas, das die SC wollen.
```
````

### Format rules

- **One stat block per code block.** Only `name` is required. Always set `art` as well; otherwise the plugin has to guess the type.
- **Indent by two spaces per level.** YAML does not allow tabs. The plugin converts them if it cannot read the block otherwise,
  but only spaces are reliable.
- **Lists under `faehigkeiten`** start with two spaces and `- name:`. `art` and `text` follow below with four spaces.
- **Put special characters in quotes.** This applies if a value contains a colon followed by a space or a `#`, or starts with a
  character such as `*`, `&`, `!`, `?`, `-`, `{`, `[`, `%`, `@` or `` ` ``. Feature texts are the usual case.
- **Multi-line text** starts with `|-` (keeps line breaks) or `>` (becomes one paragraph). The text goes on the lines below,
  two spaces deeper than the field.

### If something is wrong

| What you see | Cause | Fix |
| --- | --- | --- |
| „Dieser Wertekasten ist kein gültiges YAML“ (not valid YAML) | Inconsistent indentation, or special characters without quotes | Indent with spaces, put the value in `"…"` |
| „Unbekannter Wertekasten“ (unknown stat block) | `name` is missing, or the type is neither given nor possible to guess | Add `name` and `art` |
| Features are missing | The list is indented incorrectly | `- name:` with two spaces, the other fields with four |
| The attack is missing | `bonus`, `waffe` and so on are not below `angriff:` | Indent them by two spaces |
| Text is cut off | In YAML, a `#` after a space starts a comment | Put the whole value in `"…"` |
| An environment appears as an adversary | `art` is missing and `tp`, `stress`, `schwellen`, `angriff` or `ziele_taktiken` is set | Set `art: schauplatz` and leave these fields out |

### The `id` field

When you insert from the library, the plugin adds an `id`. The marked values belong to it: two stat blocks with the same `id`
share hit points and conditions. You can change it freely. Without an `id`, the plugin uses the file path and the name; moving or
renaming the note then loses the marked values.

## Fields

The plugin does not show empty or missing fields.

### Adversaries

| Field | Meaning | Example |
| --- | --- | --- |
| `art` | Card type | `gegner` |
| `name` | Name, required | `Arkane Söldnerin` |
| `rang` | Tier 1 to 4 | `1` |
| `typ` | Adversary type, see [Battle points](#battle-points) | `Anführer*in` |
| `beschreibung` | Short description | `Eine Söldnerin …` |
| `ziele_taktiken` | Motives and tactics | `Sprengen, befehlen` |
| `schwierigkeitsgrad` | Difficulty of rolls against the adversary | `14` |
| `schwellen` | Major and Severe damage thresholds | `8/14` |
| `tp` | Number of hit points | `6` |
| `stress` | Number of stress slots | `3` |
| `angriff` | Standard attack with `bonus` (modifier), `waffe` (weapon), `distanz` (range), `schaden` (damage), `schadenstyp` (damage type) | |
| `erfahrung` | Experiences, separated by commas | `Magisches Wissen +2` |
| `faehigkeiten` | List of features | |

If the type contains a horde size such as `Horde (2/TP)`, the stat block shows the remaining size as soon as you mark hit points.

### Environments

| Field | Meaning | Example |
| --- | --- | --- |
| `art` | Card type | `schauplatz` |
| `name`, `rang`, `beschreibung`, `schwierigkeitsgrad` | Same as for adversaries | |
| `typ` | `Erkundung` (exploration), `Sozial` (social), `Gelände` (traversal) or `Ereignis` (event) | `Sozial` |
| `anregungen` | Impulses | `Billig kaufen und teuer verkaufen` |
| `moegliche_gegner` | Potential adversaries | `Maskierter Dieb, Händlerin` |
| `faehigkeiten` | Features | |

Environments have no hit points, stress or conditions and do not count towards battle points.

### Features

| Field | Meaning |
| --- | --- |
| `name` | Name of the feature |
| `art` | `Aktion` (action), `Reaktion` (reaction) or `Passiv` (passive) |
| `text` | Description, may contain Markdown |
| `anwendungen` | Number of uses, creates checkboxes |
| `countdown` | Starting value of a countdown, creates checkboxes |

The plugin recognizes three things in the text by itself:

- **A countdown in `art`:** `Reaktion: Countdown (Schleife 1W6)` becomes a reaction with six checkboxes and the notes „zufälliger
  Startwert“ (random starting value) and „Schleife“ (loop). Rolling the starting value and resetting the loop is up to you.
- **Fear features:** they are marked if the text tells you to spend Fear („… Furcht aus“, or "spend Fear" and
  "spend 2 Fear" in English texts), or if the name or `art` contains „Furchtfähigkeit“.
- **Feature questions:** passages in italics (`_…_`) that end with a question mark or stand at the end of the text are set apart
  below the description.

## Using a stat block

**Damage thresholds:** „LEICHT“ (minor) marks one hit point, „MITTEL“ (major) two, „SCHWER“ (severe) three. The optional massive
damage rule adds „MASSIV“ with four. Alt+click clears the same number again.

**Rolling:** click the attack modifier or a dice expression such as `1W8+4` (German notation for 1d8+4). The result appears as a
notice.

**Footer:**

| Symbol | Effect |
| --- | --- |
| − / + | Number of copies (adversaries only), each with its own hit points and conditions |
| Copy | Copies the stat block as a code block to the clipboard, with a new `id` and no marked values |
| Trash can | Removes the code block from the note after asking |
| Color field | Color of this stat block |

Before deleting, the plugin checks that there really is a stat block at that position. If it cannot tell for certain, it deletes
nothing and says so.

## Conditions

Below every adversary are the three standard conditions **Versteckt** (Hidden), **Festgesetzt** (Restrained) and **Verwundbar**
(Vulnerable). Click to toggle them; hover to see the short rule. Use `+` to add your own, such as `Brand` (burning). The hourglass
next to an active condition marks it as temporary.

## Battle points

The status bar shows the total battle points of all stat blocks displayed in the current note. Hover to see the budget. This
follows the SRD section on building balanced encounters.

| Type | Cost |
| --- | --- |
| `Sozial` (Social), `Unterstützung` (Support) | 1 |
| `Horde` (Horde), `Fernkampf` (Ranged), `Leichtfuß` (Skulk), `Standard` (Standard) | 2 |
| `Anführer*in` (Leader) | 3 |
| `Schwergewicht` (Bruiser) | 4 |
| `Solo` (Solo) | 5 |
| `Lakai` (Minion) | 1 per group the size of the party, rounded up |

The budget is `(3 × number of PCs) + 2`. You can switch on the six adjustments from the SRD in the settings:

| Adjustment | Battle points |
| --- | --- |
| Easier or shorter fight | −1 |
| Two or more Solo adversaries | −2 |
| +1d4 (or a static +2) to all adversary damage rolls | −2 |
| Adversaries from a lower tier | +1 |
| No Bruisers, Hordes, Leaders or Solos | +1 |
| Harder or longer fight | +2 |

## Your own library

Enter a folder of your vault in the settings. The plugin reads it including subfolders:

| File | What is read |
| --- | --- |
| `.json`, `.yml`, `.yaml` | One stat block or a list of stat blocks |
| `.md` | All `dolchherz` and `daggerheart` code blocks |

The entries appear in the search with the note „eigene Datei“ (own file). After changes, run „Bibliothek aktualisieren“. If one of
your stat blocks has the same name as a built-in one, the built-in one wins as long as the setting for duplicate names is on.

If `art` is missing, the plugin guesses the type: with `tp`, `stress`, `schwellen`, `angriff` or `ziele_taktiken` it is an
adversary, with `anregungen`, `moegliche_gegner` or an environment type it is an environment. If nothing matches, the entry is
skipped.

## English stat blocks

The plugin also shows `daggerheart` code blocks from BeastVault. It translates the field names, not the texts:

| English | German |
| --- | --- |
| `tier`, `rank` | `rang` |
| `type` | `typ` |
| `desc`, `description` | `beschreibung` |
| `difficulty` | `schwierigkeitsgrad` |
| `motives`, `motives_and_tactics` | `ziele_taktiken` |
| `thresholds` | `schwellen` |
| `hp` | `tp` |
| `xp`, `experience` | `erfahrung` |
| `weapon`, `range`, `damage`, `dmg` | `waffe`, `distanz`, `schaden` |
| `features`, `feats` | `faehigkeiten` |
| `impulses` | `anregungen` |
| `adversaries`, `potential_adversaries` | `moegliche_gegner` |

**Limitation:** the English field `attack` (attack modifier) is not carried over yet. Rename it to `bonus` and the value appears.

The plugin does not read code blocks from Fantasy Statblocks (`statblock`).

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| „Standardfarbe“ | `#8A5CF5` | Color of new stat blocks |
| „Farbwahl je Karte anzeigen“ | on | Color field in the footer |
| „"Massiv"-Schwelle anzeigen“ | off | Fourth button for the optional massive damage rule |
| „Anzahl der Spielcharaktere“ | 4 | Number of PCs; sets the budget and the size of minion groups |
| „Anpassungen des Kampfpunkte-Budgets“ | all off | See [Battle points](#battle-points) |
| „Ordner für eigene Wertekasten“ | empty | See [Your own library](#your-own-library) |
| „Einträge mit doppeltem Namen ignorieren“ | on | Only the first stat block found with a name is used |
| „Abweichungen von den Rang-Richtwerten melden“ | off | Note in the stat block if difficulty or thresholds differ from the guidelines for the tier |

„Über dieses Plugin“ (about this plugin) shows the installed version and links to the German manual and this repository.
