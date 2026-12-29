# Entwicklung

[English](development.md) · Deutsch · [Zurück zur Übersicht](../README.de.md)

## Bauen und prüfen

Du brauchst Node.js 22 (LTS „Jod“, wie in der CI).

```sh
git clone https://github.com/MorastBlitz/dolchherz.gegner && cd dolchherz.gegner
npm ci
npm run build
npm run pruefen
```

| Befehl | Wirkung |
| --- | --- |
| `npm run dev` | Baut `main.js` bei jeder Änderung neu |
| `npm run build` | Typprüfung und fertiges `main.js` |
| `npm run pruefen` | Prüft Datenbestand, Kartenerkennung, Kampfpunkte und Würfelauswertung |

Der Prüflauf ersetzt Obsidian durch eine Attrappe (`scripts/obsidian-stub.ts`) und braucht deshalb keine laufende Oberfläche. Er
liest nur `data/gegner.json` und `data/schauplaetze.json`. Die Darstellung in Obsidian prüft er nicht.

`node_modules` enthält ein Programm für genau ein Betriebssystem. Nach einem Wechsel zwischen Windows, macOS und Linux `npm ci`
erneut ausführen.

## Aufbau

| Pfad | Inhalt |
| --- | --- |
| `src/main.ts` | Einstieg: Codeblöcke, Befehle, Menüband, Statusleiste |
| `src/registry.ts` | Kartenregister und die Schnittstelle `Kartendefinition` |
| `src/cards/` | Ein Kartentyp je Datei |
| `src/model/` | Einlesen und Vereinheitlichen der Daten, Bibliothek |
| `src/regeln/` | Kampfpunkte, Typen, Richtwerte und Zustände aus dem SRD |
| `src/ui/` | Bausteine der Darstellung, Suche, Fußzeile |
| `src/i18n.ts` | Alle Texte der Oberfläche; eine weitere Sprache ist ein zusätzliches Objekt |
| `data/` | Datenbestand aus der deutschen SRD-Übersetzung |
| `scripts/` | Prüflauf |

## Neuen Kartentyp ergänzen

1. **Typ anlegen** in `src/types.ts`, abgeleitet von den gemeinsamen Feldern, und in `Karte` aufnehmen.
2. **Karte schreiben:** eine Datei in `src/cards/`, die `Kartendefinition` umsetzt. Pflicht sind `art`, `bezeichnung`, `erkennen`,
   `lesen`, `untertitel`, `beschreibung` und `rendern`. Bausteine für die Darstellung stehen in `src/ui/primitives.ts`.
3. **Registrieren** mit einer Zeile in `src/cards/index.ts`.
4. **Daten einbinden**, falls sie mitgeliefert werden sollen: Import in `src/model/library.ts`, dazu eine Prüfung in
   `scripts/pruefe-daten.ts`.

Einfügebefehl, Menüeintrag und Suche entstehen dann von selbst. Optionale Teile der Schnittstelle:

| Methode oder Feld | Wirkung |
| --- | --- |
| `anzahlbar` | Mehrere Exemplare je Wertekasten |
| `kampfpunkttyp` | Zählt zu den Kampfpunkten |
| `zustaende` | Zustandsleiste |
| `hinweise` | Prüfung gegen Richtwerte |
| `vorlage` | Leeres Gerüst und der Befehl dazu |

## Daten

| Kartentyp | Datei | Einträge | Im Plugin |
| --- | --- | --- | --- |
| Gegner\*in | `data/gegner.json` | 129 | ja |
| Schauplatz | `data/schauplaetze.json` | 19 | ja |
| Abstammung | `data/abstammungen.json` | 18 | geplant |
| Gemeinschaft | `data/gemeinschaften.json` | 9 | geplant |
| Domänenkarte | `data/domaenen.json` | 189 | geplant |
| Klasse | `data/klassen.json` | 9 | geplant |
| Subklasse | `data/subklassen.json` | 54 | geplant |
| Waffe | `data/waffen.json` | 192 | geplant |
| Rüstung | `data/ruestungen.json` | 34 | geplant |
| Verbrauchsgut | `data/verbrauchsgueter.json` | 60 | geplant |
| Beute | `data/beute.json` | 60 | geplant |

Die geplanten Bestände sind Kartentexte und Tabellenwerte und müssen erst auf das Modell in `src/types.ts` abgebildet werden. Für
alle Daten gilt die [Lizenz der Spielinhalte](../README.de.md#lizenz-und-rechtliches), nicht die MIT-Lizenz.

## Unterschiede zu BeastVault

| Bereich | BeastVault | dolchherz.gegner |
| --- | --- | --- |
| Sprache | Englisch | Deutsch: Oberfläche, Befehle, Feldnamen und Daten |
| Codeblock | `daggerheart` | `dolchherz`; `daggerheart` bleibt lesbar |
| Zustände | geplant | Standardzustände und eigene, auch als vorübergehend |
| Kampfpunkte | Summe in der Statusleiste | zusätzlich Budget und die sechs Anpassungen aus dem SRD |
| Richtwerte | – | Hinweis bei Abweichungen vom Rang |
| Fantasy Statblocks | optional | nicht enthalten, damit fremde Blöcke keine Meldung erzeugen |
| Paketverwaltung | pnpm | npm |

## Release

1. Version in `package.json`, `package-lock.json` und `manifest.json` erhöhen und in `versions.json` mit der kleinsten
   unterstützten Obsidian-Version eintragen.
2. Committen, dann einen Tag mit genau dieser Versionsnummer ohne vorangestelltes `v` setzen und pushen.
3. Der Workflow `release.yml` prüft die Versionen, baut das Plugin und legt ein Release als **Entwurf** an. Beschreibung ergänzen
   und veröffentlichen.
