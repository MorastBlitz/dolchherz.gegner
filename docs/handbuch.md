# Handbuch

[English](manual.md) · Deutsch · [Zurück zur Übersicht](../README.de.md)

- [Befehle](#befehle)
- [Wertekasten von Hand schreiben](#wertekasten-von-hand-schreiben)
- [Felder](#felder)
- [Bedienung des Wertekastens](#bedienung-des-wertekastens)
- [Zustände](#zustände)
- [Kampfpunkte](#kampfpunkte)
- [Eigene Bibliothek](#eigene-bibliothek)
- [Englische Wertekästen](#englische-wertekästen)
- [Einstellungen](#einstellungen)

## Befehle

Alle Befehle stehen in der Befehlspalette (`Strg/Cmd+P`) und im Menü der gekreuzten Schwerter im Menüband. Für häufig genutzte
Befehle lohnt sich eine Tastenkombination.

| Befehl | Wirkung |
| --- | --- |
| Einfügen aus Bibliothek: Gegner\*in / Schauplatz | Öffnet die Suche und fügt den gewählten Wertekasten ein |
| Vorlage einfügen: Gegner\*in / Schauplatz | Fügt ein leeres Gerüst ein, ohne den Codeblock drumherum |
| Bibliothek aktualisieren | Liest den Ordner für eigene Wertekästen neu ein |
| Markierten Kartenzustand zurücksetzen | Verwirft die markierten Werte **aller** Wertekästen, auch Anzahl und Farbe |

## Wertekasten von Hand schreiben

Ein Wertekasten ist ein Codeblock mit der Sprache `dolchherz`. Darin steht YAML:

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

Und ein Schauplatz:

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

### Regeln für das Format

- **Ein Wertekasten je Codeblock.** Pflicht ist nur `name`. Setze trotzdem immer auch `art`, sonst muss das Plugin den Typ erraten.
- **Mit zwei Leerzeichen je Ebene einrücken.** Tabulatoren sind in YAML nicht erlaubt. Das Plugin wandelt sie zwar um, wenn der
  Block sonst nicht lesbar ist, verlässlich sind aber nur Leerzeichen.
- **Listen unter `faehigkeiten`** beginnen mit zwei Leerzeichen und `- name:`. `art` und `text` stehen darunter mit vier Leerzeichen.
- **Sonderzeichen in Anführungszeichen setzen.** Das gilt, wenn ein Wert einen Doppelpunkt mit Leerzeichen oder ein `#` enthält
  oder mit einem Zeichen wie `*`, `&`, `!`, `?`, `-`, `{`, `[`, `%`, `@` oder `` ` `` beginnt. Meist trifft es Fähigkeitstexte.
- **Mehrzeiliger Text** beginnt mit `|-` (Zeilenumbrüche bleiben) oder `>` (wird ein Absatz). Der Text steht in den Zeilen
  darunter, zwei Leerzeichen tiefer als das Feld.

### Wenn etwas nicht stimmt

| Was du siehst | Ursache | Abhilfe |
| --- | --- | --- |
| „Dieser Wertekasten ist kein gültiges YAML“ | Uneinheitliche Einrückung oder Sonderzeichen ohne Anführungszeichen | Mit Leerzeichen einrücken, den Wert in `"…"` setzen |
| „Unbekannter Wertekasten“ | `name` fehlt, oder der Typ ist weder angegeben noch zu erraten | `name` und `art` ergänzen |
| Fähigkeiten fehlen | Die Liste ist falsch eingerückt | `- name:` mit zwei, die übrigen Felder mit vier Leerzeichen |
| Angriff fehlt | `bonus`, `waffe` usw. stehen nicht unter `angriff:` | Um zwei Leerzeichen einrücken |
| Text bricht ab | Ein `#` nach einem Leerzeichen beginnt in YAML einen Kommentar | Den ganzen Wert in `"…"` setzen |
| Schauplatz erscheint als Gegner | `art` fehlt, und `tp`, `stress`, `schwellen`, `angriff` oder `ziele_taktiken` ist gesetzt | `art: schauplatz` setzen, diese Felder weglassen |

### Das Feld `id`

Beim Einfügen aus der Bibliothek vergibt das Plugin eine `id`. An ihr hängen die markierten Werte: Zwei Wertekästen mit derselben
`id` teilen sich Trefferpunkte und Zustände. Du darfst sie frei ändern. Fehlt sie, gelten Dateipfad und Name als Kennung; nach dem
Verschieben oder Umbenennen der Notiz sind die markierten Werte dann weg.

## Felder

Leere und fehlende Felder zeigt das Plugin nicht an.

### Gegner\*innen

| Feld | Bedeutung | Beispiel |
| --- | --- | --- |
| `art` | Kartentyp | `gegner` |
| `name` | Name, Pflichtfeld | `Arkane Söldnerin` |
| `rang` | Rang 1 bis 4 | `1` |
| `typ` | Gegnertyp, siehe [Kampfpunkte](#kampfpunkte) | `Anführer*in` |
| `beschreibung` | Kurzbeschreibung | `Eine Söldnerin …` |
| `ziele_taktiken` | Ziele und Taktiken | `Sprengen, befehlen` |
| `schwierigkeitsgrad` | Schwierigkeitsgrad der Würfe gegen sie | `14` |
| `schwellen` | Mittlere und Schwere Schadensschwelle | `8/14` |
| `tp` | Anzahl der Trefferpunkte | `6` |
| `stress` | Anzahl der Stressfelder | `3` |
| `angriff` | Standardangriff mit `bonus`, `waffe`, `distanz`, `schaden`, `schadenstyp` | |
| `erfahrung` | Erfahrungen, durch Komma getrennt | `Magisches Wissen +2` |
| `faehigkeiten` | Liste der Fähigkeiten | |

Steht im Typ eine Hordengröße wie `Horde (2/TP)`, zeigt der Wertekasten die verbleibende Größe an, sobald du Trefferpunkte markierst.

### Schauplätze

| Feld | Bedeutung | Beispiel |
| --- | --- | --- |
| `art` | Kartentyp | `schauplatz` |
| `name`, `rang`, `beschreibung`, `schwierigkeitsgrad` | wie bei Gegner\*innen | |
| `typ` | `Erkundung`, `Sozial`, `Gelände` oder `Ereignis` | `Sozial` |
| `anregungen` | Anregungen | `Billig kaufen und teuer verkaufen` |
| `moegliche_gegner` | Mögliche Gegner\*innen | `Maskierter Dieb, Händlerin` |
| `faehigkeiten` | Merkmale | |

Schauplätze haben keine Trefferpunkte, keinen Stress und keine Zustände und zählen nicht zu den Kampfpunkten.

### Fähigkeiten

| Feld | Bedeutung |
| --- | --- |
| `name` | Name der Fähigkeit |
| `art` | `Aktion`, `Reaktion` oder `Passiv` |
| `text` | Beschreibung, darf Markdown enthalten |
| `anwendungen` | Anzahl der Anwendungen, erzeugt Kästchen zum Abhaken |
| `countdown` | Startwert eines Countdowns, erzeugt Kästchen zum Abhaken |

Drei Dinge erkennt das Plugin im Text selbst:

- **Countdown in `art`:** `Reaktion: Countdown (Schleife 1W6)` ergibt eine Reaktion mit sechs Kästchen und den Hinweisen
  „zufälliger Startwert“ und „Schleife“. Den Startwert würfeln und die Schleife zurücksetzen musst du selbst.
- **Furchtfähigkeit:** Sie wird gekennzeichnet, wenn der Text zum Ausgeben von Furcht auffordert („… Furcht aus“) oder wenn Name
  oder Art das Wort „Furchtfähigkeit“ enthalten.
- **Merkmal-Fragen:** Kursive Passagen (`_…_`), die mit einem Fragezeichen enden oder am Textende stehen, erscheinen abgesetzt
  unter der Beschreibung.

## Bedienung des Wertekastens

**Schadensschwellen:** LEICHT markiert einen Trefferpunkt, MITTEL zwei, SCHWER drei. Mit der optionalen Regel „Massive Schäden“
kommt MASSIV mit vier dazu. Alt+Klick löscht dieselbe Anzahl wieder.

**Würfeln:** Klicke auf den Angriffsmodifikator oder auf einen Würfelausdruck wie `1W8+4`. Das Ergebnis erscheint als Meldung.

**Fußzeile:**

| Symbol | Wirkung |
| --- | --- |
| − / + | Anzahl der Exemplare (nur Gegner\*innen); jedes hat eigene Trefferpunkte und Zustände |
| Kopieren | Legt den Wertekasten mit neuer `id` und ohne markierte Werte als Codeblock in die Zwischenablage |
| Papierkorb | Entfernt den Codeblock nach Rückfrage aus der Notiz |
| Farbfeld | Farbe dieses Wertekastens |

Vor dem Löschen prüft das Plugin, ob an der Stelle wirklich ein Wertekasten steht. Lässt sich das nicht sicher feststellen, löscht
es nichts und sagt dir das.

## Zustände

Unter jedem Wertekasten für Gegner\*innen stehen die drei Standardzustände **Versteckt**, **Festgesetzt** und **Verwundbar**. Ein
Klick schaltet sie um, beim Überfahren erscheint die Kurzregel. Über `+` trägst du eigene Zustände ein, etwa `Brand`. Die Sanduhr
neben einem aktiven Zustand markiert ihn als vorübergehend.

## Kampfpunkte

Die Statusleiste zeigt die Summe der Kampfpunkte aller Wertekästen, die in der aktuellen Notiz angezeigt werden. Beim Überfahren
erscheint das Budget. Grundlage ist der SRD-Abschnitt „Ausgewogene Begegnungen erschaffen“.

| Typ | Kosten |
| --- | --- |
| Sozial, Unterstützung | 1 |
| Horde, Fernkampf, Leichtfuß, Standard | 2 |
| Anführer\*in | 3 |
| Schwergewicht | 4 |
| Solo | 5 |
| Lakai | 1 je Gruppe in Größe der Spielrunde, aufgerundet |

Das Budget beträgt `(3 × Anzahl SC) + 2`. Die sechs Anpassungen aus dem SRD schaltest du in den Einstellungen ein:

| Anpassung | Kampfpunkte |
| --- | --- |
| Leichterer oder kürzerer Kampf | −1 |
| Zwei oder mehr Solo-Gegner\*innen | −2 |
| Allen gegnerischen Schadenswürfen +1W4 (oder statisch +2) | −2 |
| Gegner aus einem niedrigeren Rang | +1 |
| Keine Schwergewichte, Horden, Anführer\*innen oder Solo | +1 |
| Härterer oder längerer Kampf | +2 |

## Eigene Bibliothek

Gib in den Einstellungen einen Ordner deines Vaults an. Das Plugin liest ihn samt Unterordnern:

| Datei | Gelesen wird |
| --- | --- |
| `.json`, `.yml`, `.yaml` | Ein Wertekasten oder eine Liste von Wertekästen |
| `.md` | Alle Codeblöcke `dolchherz` und `daggerheart` |

Die Einträge erscheinen in der Suche mit dem Zusatz „eigene Datei“. Führe nach Änderungen „Bibliothek aktualisieren“ aus. Hat ein
eigener Wertekasten denselben Namen wie ein eingebauter, gewinnt der eingebaute, solange die Einstellung für doppelte Namen an ist.

Fehlt `art`, errät das Plugin den Typ: Mit `tp`, `stress`, `schwellen`, `angriff` oder `ziele_taktiken` ist es ein\*e Gegner\*in,
mit `anregungen`, `moegliche_gegner` oder einem Schauplatztyp ein Schauplatz. Passt nichts davon, wird der Eintrag übergangen.

## Englische Wertekästen

Codeblöcke `daggerheart` aus BeastVault zeigt das Plugin ebenfalls an. Es übersetzt die Feldnamen, nicht die Texte:

| Englisch | Deutsch |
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

**Einschränkung:** Das englische Feld `attack` (Angriffsmodifikator) wird noch nicht übernommen. Benenne es in `bonus` um, dann
erscheint der Wert.

Codeblöcke von Fantasy Statblocks (`statblock`) liest das Plugin nicht.

## Einstellungen

| Einstellung | Standard | Wirkung |
| --- | --- | --- |
| Standardfarbe | `#8A5CF5` | Farbe neuer Wertekästen |
| Farbwahl je Karte anzeigen | an | Farbfeld in der Fußzeile |
| „Massiv“-Schwelle anzeigen | aus | Vierter Knopf für die optionale Regel „Massive Schäden“ |
| Anzahl der Spielcharaktere | 4 | Bestimmt Budget und Größe der Lakaiengruppen |
| Anpassungen des Kampfpunkte-Budgets | alle aus | Siehe [Kampfpunkte](#kampfpunkte) |
| Ordner für eigene Wertekasten | leer | Siehe [Eigene Bibliothek](#eigene-bibliothek) |
| Einträge mit doppeltem Namen ignorieren | an | Nur der zuerst gefundene Wertekasten wird verwendet |
| Abweichungen von den Rang-Richtwerten melden | aus | Hinweis im Wertekasten, wenn Schwierigkeitsgrad oder Schwellen abweichen |

Unter „Über dieses Plugin“ stehen die installierte Version und Links zu diesem Handbuch und zum Repository.
