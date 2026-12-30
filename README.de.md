# dolchherz.gegner

[![MIT-Lizenz](https://img.shields.io/badge/Lizenz-MIT-blue)](LICENSE)

[English](README.md) · Deutsch

Ein Daggerheart™-kompatibles Plugin für [Obsidian](https://obsidian.md): Wertekästen für Gegner\*innen und Schauplätze, die du
als Spielleitung durchsuchen, einfügen, zum Würfeln nutzen und während der Sitzung mitverfolgen kannst. **Oberfläche,
Feldnamen und alle Spieldaten sind deutsch.**

**Inoffizielles Fanprojekt**, ohne Verbindung zu Critical Role, Darrington Press oder Pegasus Spiele. Es ist eine deutsche
Bearbeitung von [BeastVault](https://github.com/ly0va/beastvault) von Lev Potomkin.

## Was du brauchst

| | |
| --- | --- |
| **Obsidian** | Version 1.9.14 oder neuer |
| **Sprache** | Deutsch. Für englische Wertekästen gibt es [BeastVault](https://github.com/ly0va/beastvault). |
| **Spieldaten** | Enthalten: 129 Gegner\*innen und 19 Schauplätze aus der deutschen Übersetzung des SRD |

## Installation

1. Lege in deinem Vault den Ordner `.obsidian/plugins/dolchherz.gegner` an.
2. Kopiere `main.js`, `manifest.json` und `styles.css` aus dem
   [neuesten Release](https://github.com/MorastBlitz/dolchherz.gegner/releases/latest) hinein.
3. Starte Obsidian neu, falls es geöffnet war.
4. Aktiviere **dolchherz.gegner** unter Einstellungen → Community-Plugins.

Zum Aktualisieren ersetzt du die drei Dateien. Deine markierten Werte und Einstellungen stehen im selben Ordner in `data.json`;
diese Datei bleibt, wie sie ist.

## Erste Schritte

1. Öffne eine Notiz und drücke `Strg/Cmd+P`.
2. Wähle „Einfügen aus Bibliothek: Gegner\*in“ oder „Einfügen aus Bibliothek: Schauplatz“.
3. Suche nach Name, Typ oder Beschreibung und drücke die Eingabetaste.

Das Plugin fügt einen Codeblock `dolchherz` ein und zeigt ihn als Wertekasten an. Die gekreuzten Schwerter im Menüband bieten
dieselben Befehle.

| Klick auf | Wirkung |
| --- | --- |
| Angriffsmodifikator oder Schadenswürfel | Würfelt |
| Schwellen-Knopf | Markiert die Trefferpunkte; Alt+Klick löscht sie wieder |
| − / + in der Fußzeile | Anzahl der Exemplare, jedes mit eigenen Trefferpunkten und Zuständen |

Du kannst auch eigene Wertekästen schreiben. Das [Handbuch](docs/handbuch.md) erklärt das Format und jedes Feld.

## Was es kann

- Verfolgt Trefferpunkte, Stress, Anwendungen und Countdowns und merkt sie sich über das Schließen von Obsidian hinaus
- Verfolgt Zustände: die drei Standardzustände und eigene, die sich jeweils als vorübergehend markieren lassen
- Zählt in der Statusleiste die Kampfpunkte der aktuellen Notiz, mit Budget und den sechs Anpassungen aus dem SRD
- Lädt eigene Wertekästen aus einem Ordner im Vault (JSON, YAML oder Markdown)
- Liest `daggerheart`-Codeblöcke mit englischen Feldnamen ([Einzelheiten](docs/handbuch.md#englische-wertekästen))
- Kennzeichnet Furchtfähigkeiten und zeigt die Größe von Horden
- Meldet auf Wunsch Werte, die von den SRD-Richtwerten des Rangs abweichen

## Dokumentation

| | Deutsch | English |
| --- | --- | --- |
| Das Plugin benutzen: Format der Wertekästen, Felder, eigene Bibliothek, Einstellungen | [Handbuch](docs/handbuch.md) | [Manual](docs/manual.md) |
| Am Plugin arbeiten: Bauen, Prüfen, neue Kartentypen, Daten | [Entwicklung](docs/entwicklung.md) | [Development](docs/development.md) |

Die Einstellungen des Plugins verweisen auf dieses Repository, das Handbuch und die Lizenz.

## Stand

Gegner\*innen und Schauplätze sind fertig. Im Repository liegen außerdem die deutschen Daten für Abstammungen, Gemeinschaften,
Domänenkarten, Klassen, Subklassen, Waffen, Rüstungen, Verbrauchsgüter und Beute; das Plugin zeigt sie noch nicht an. Was genau
vorliegt, steht in der [Entwicklungsdoku](docs/entwicklung.md#daten).

## Dank

- [BeastVault](https://github.com/ly0va/beastvault) von Lev Potomkin (MIT) ist die Grundlage dieses Plugins.
- [DaggerForge](https://github.com/Torutu/daggerforge) hat die Architektur beeinflusst.
- [daggerheart-srd](https://github.com/seansbox/daggerheart-srd) von seansbox ist die Markdown-Fassung des SRD hinter der Übersetzung.
- [daggerheart-srd-ger](https://github.com/MorastBlitz/daggerheart-srd-ger) ist die deutsche Übersetzung, aus der die Daten
  stammen. Sie wurde mit KI-Werkzeugen erstellt und anschließend redaktionell bearbeitet und geprüft.

## Lizenz und Rechtliches

**Code:** [MIT-Lizenz](LICENSE), © 2025 Lev Potomkin (BeastVault), © 2026 MorastBlitz (diese Fassung).

**Spielinhalte:** Die MIT-Lizenz gilt nicht für die Texte und Werte in `data/`, die auch in `main.js` eingebaut sind. Für sie gilt:

> This product includes materials from the Daggerheart System Reference Document 1.0, © Critical Role, LLC. under the terms of
> the Darrington Press Community Gaming (DPCGL) License. More information can be found at <https://www.daggerheart.com>.

Der Lizenztext steht unter <https://darringtonpress.com/license/>. Urheber des Originalmaterials ist Darrington Press. Es wurde
verändert: seansbox hat es nach Markdown übertragen, MorastBlitz hat es ins Deutsche übersetzt und in Datendateien umgewandelt.

Daggerheart™, Darrington Press™ und Critical Role™ sind Marken ihrer jeweiligen Inhaber. Sie werden hier nur genannt, um zu
beschreiben, womit das Plugin kompatibel ist.
