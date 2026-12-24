# Karten: Stadtplan, Dungeon, Kämpfe

Karten sind Textdateien im Ordner `orte/`. Jede Karte ist aus Zeichen gemalt: **16 Zeilen mit je 16 Zeichen**. Norden ist oben. Gezählt wird ab 0 von links oben: x nach rechts, y nach unten.

Am schnellsten geht es, eine Karte der Vorlage zu ändern.

![Die Karte des Kellers im Editor](bilder/karte-keller.png)

## Felder mit Namen

Statt Felder abzuzählen, gibst du ihnen einen Namen. Unter `felder` steht links ein **kleiner Buchstabe oder eine Ziffer aus dem Plan** oder die **Lage** `"x,y"`:

```json
  "felder": {
    "e": "eingang",
    "f": "fackel",
    "k": {"name": "kiste", "art": "truhe"},
    "5,2": "spinnen"
  }
```

Im Skript heißt das Feld dann einfach `stelle fackel`, `truhe kiste`, `eingang eingang, nord`.

Mit `art` liegt dort etwas anderes als ein Gang: `truhe`, `tür`, `säule`, `geheimwand`, `treppe_hinab`, `treppe_hinauf`, `ausgang`. Ein `ausgang` sieht aus wie eine Treppe und führt hinaus, ohne weitere Zeile im Skript.

Im Editor: **F12** springt von `stelle fackel` ins Feld der Karte und zurück.

## Stadtplan

```json
{
  "plan": [
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,a.b,,,,,,,,,",
    ",,,,,.W,,,,,,,,,",
    ",,c,H..1.K,,,,,,",
    ",,,......p.a,,,,",
    ",,,,b..T,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,"
  ],
  "felder": {"p": "platz", "1": "brunnen"},
  "gebäude": {
    "W": {"art": "sonder", "name": "Haus der Witwe"},
    "H": {"art": "herberge", "name": "Zur alten Birke"},
    "K": {"art": "krämer", "name": "Krämerladen"},
    "T": {"art": "kneipe", "name": "Zum trockenen Krug"}
  },
  "haustür": ["„Wir kaufen nichts!“", "Niemand öffnet."],
  "gerüchte": ["Im Keller der Witwe soll es spuken."]
}
```

| Zeichen | Feld |
|---|---|
| `.` | Straße, nur hier kann man gehen |
| `,` | Wiese |
| `~` | Wasser |
| `a` `b` `c` `d` | Wohnhaus: Steinhaus, Blockhaus, Fachwerk, Ziegeldach |
| `A` bis `Z` | Gebäude, erklärt unter `gebäude` |
| Ziffern, übrige Kleinbuchstaben | Felder mit Namen |

| `art` des Gebäudes | Was es ist |
|---|---|
| `herberge`, `kneipe`, `schmied`, `heiler` | wie im Spiel, sofort benutzbar |
| `krämer`, `waffenhändler`, `kräuterhändler` | Läden mit Waren und Preisen des Spiels |
| `tempel` | dazu `"gott": "peraine"` |
| `markt` | Marktplatz |
| `wegweiser` | Ausgang der Stadt. Wohin, steht im Skript beim Weg, siehe [Welt und Reisen](Welt-und-Reisen) |
| `sonder` | eigenes Gebäude. Was darin geschieht, steht im Skript unter `gebäude "Name"` |

- Jedes Gebäude muss an eine Straße grenzen.
- **Aussehen:** `"aussehen": "aussehen.blockhaus"` am Gebäude nimmt eines der vier Häuser des Spiels (`steinhaus`, `blockhaus`, `fachwerk`, `ziegeldach`).
- **Eigene Gebäudearten** stehen in `allgemein/gebaeudearten.json`, etwa `"mühle": {"wie": "sonder", "aussehen": "muehle"}`, und im Plan als `"art": "gebäudearten.mühle"`. Eigene Bilder dafür liegen in `bilder/gebaeude/muehle/` (`HOUSE1_00.png` bis `HOUSE1_19.png`). Die musst du nicht malen: `vorne.png` und `seite.png` (oder `.jpg`) hineinlegen, Rechtsklick, `Hausbilder aus vorne und seite rechnen`, Schritt für Schritt unter [Bilder: Ein eigenes Haus](Bilder#ein-eigenes-haus). Beispiel: die Mühle im Beispielabenteuer, mehr in [daten.md](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/daten.md#gebäudearten-und-aussehen). Als Vorlage: Rechtsklick auf `bilder/gebaeude`, `Häuser des Spiels als Vorlage auspacken`, dann einen Ordner `vorlage_…` kopieren, umbenennen und übermalen.
- `haustür`: zwei Antworten an gewöhnlichen Wohnhäusern, jemand ist da und niemand ist da.
- `gerüchte`: 1 bis 10 Sätze, die man in der Kneipe hört.

## Dungeon

Das ist der Keller der Vorlage, etwas gekürzt. Kopier ihn nicht über ihre `orte/keller.json`: Dort gibt es zusätzlich das Feld `geheimwand` und den Kampf mit der Spinnenmutter, und das Skript der Vorlage braucht beide.

```json
{
  "name": "Der Keller der Witwe",
  "ebenen": [
    [
      "################",
      "#k....#####Gh###",
      "#####.#####r####",
      "#.....D..##.####",
      "#.###.##.##.####",
      "#.###.##.D...z##",
      "#.....##.#######",
      "########s#######",
      "########f#######",
      "########e#######",
      "########t#######",
      "################",
      "################",
      "################",
      "################",
      "################"
    ]
  ],
  "felder": {
    "e": "eingang",
    "s": "spuren",
    "f": "fackel",
    "k": {"name": "kiste", "art": "truhe"},
    "t": {"name": "treppe", "art": "ausgang"},
    "z": "zeichen",
    "r": "tafel",
    "h": {"name": "schatz", "art": "truhe"},
    "5,2": "spinnen"
  },
  "türen": [
    {"feld": [9, 5], "einschlagen": 15, "schloss": 2, "foramen": 2}
  ],
  "kämpfe": [
    {
      "name": "spinnen",
      "feld": "spinnen",
      "ap": 10,
      "gegner": ["monster.höhlenspinne_stufe_1", "monster.höhlenspinne_stufe_1"]
    }
  ]
}
```

| Zeichen | Feld |
|---|---|
| `#` | Wand |
| `.` | Gang |
| `D` | Tür |
| `v` `^` | Treppe hinab, hinauf |
| `B` | Säule, versperrt den Weg |
| `C` | Truhe, ihr Inhalt steht im Skript bei `truhe` |
| `G` | Geheimwand: sieht aus wie eine Wand, das Skript kann sie öffnen |
| Ziffern, Kleinbuchstaben außer `v` | Felder mit Namen |

| Schlüssel | Bedeutung |
|---|---|
| `name` | Anzeige im Spiel |
| `ebenen` | 1 bis 15 Karten, Ebene 0 ist die oberste |
| `türen` | **verschlossene** Türen. Jede Tür ohne Eintrag geht einfach auf |
| `treppen` | Treppen zwischen zwei Ebenen: `feld`, `bild`, `ziel`, `zielblick` |
| `kämpfe` | siehe unten |

**Verschlossene Türen:** `einschlagen` ist die nötige Körperkraft, `schloss` und `foramen` sind die Erschwernis beim Schlösserknacken und beim Zauber Foramen. Das Spiel bietet alle drei Wege selbst an.

**Mehrere Ebenen:** Dann steht bei jeder Lage die Ebene vorn: `"0,5,2"` und `[0, 9, 5]` statt `"5,2"` und `[9, 5]`. Dasselbe gilt im Skript: `stelle 8,7` bei einer Ebene, sonst `stelle 0,8,7`.

**Wände:** Im Skript wählt `wände holz`, `wände marmor` oder `wände stein` das Aussehen.

## Kämpfe

Ein Kampf im Dungeon beginnt, wenn die Gruppe sein Feld betritt:

| Schlüssel | Bedeutung |
|---|---|
| `name` | Name des Kampfs, im Abenteuer nur einmal. Im Skript heißt er `kämpfe.name` |
| `feld` | hier beginnt der Kampf |
| `flucht` | dort steht die Gruppe nach einer Flucht. Ohne Angabe: das Feld, von dem sie kam |
| `ap` | Abenteuerpunkte für den Sieg, ohne Angabe 0 |
| `kampfplatz` | freiwillig: Gelände des Spiels, etwa `kampfplätze.dungeon_gewölbe`, oder eine Nummer von 1 bis 251. Ohne Angabe ein Raum im Dungeon |
| `gegner` | 1 bis 20 Namen wie im Skript, `monster.oger`, auch eigene Monster |
| `beute` | Gegenstände nach dem Sieg, wie im Skript: `gegenstände.heiltrank` |
| `geld` | zum Beispiel `{"dukaten": 1, "silber": 8}` |

Was vor dem Kampf gesagt wird, steht im Skript:

```
dungeon keller "keller"
  kampftext (kampf)                   # welcher Kampf es ist
    wenn kampf = kämpfe.spinnen
      ausgabe "Aus dem Dunkel krabbeln Spinnen!"
```

Kämpfe außerhalb eines Dungeons stehen in `allgemein/kaempfe.json`, ohne `feld`, `flucht` und `ap`. Das Skript beginnt sie mit `kampf(kämpfe.name)`.

**Ausführlich:** [daten.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/daten.md)
