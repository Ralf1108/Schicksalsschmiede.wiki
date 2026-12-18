# Dein erstes Abenteuer

In vier kleinen Schritten machst du aus der Vorlage etwas Eigenes. Vorher: [Schnellstart](Schnellstart). Das Spiel läuft nebenher, nach jedem Speichern siehst du das Ergebnis.

## Was du vor dir hast

| Datei | Inhalt |
|---|---|
| `start.abt` | die Geschichte, als Skript |
| `orte/dorf.json` | der Plan des Dorfs |
| `orte/keller.json` | die Karte des Kellers mit Kämpfen |
| `allgemein/texte_de.json` | alle Texte |
| `allgemein/namen.json` | Namen von Orten, Häusern, Personen |

Mehr dazu: [Aufbau eines Abenteuers](Aufbau-eines-Abenteuers).

## Schritt 1: Etwas finden lassen

Ein Feld im Dorf soll ein Geheimnis haben. In `start.abt` gibt es den Block `ort dorf`. Schreib unter die Stelle am Brunnen:

```
  stelle 10,5 einmal
    ausgabe "Im Gras blinkt etwas. Ihr findet ein altes Hufeisen!"
    gib gegenstände.glücksbringer
```

- `stelle 10,5` ist das Feld in Spalte 10, Zeile 5 des Dorfplans. Gezählt wird ab 0, von links oben.
- `einmal`: nur beim ersten Betreten.
- **Die Einrückung zählt.** Was weiter rechts steht, gehört zur Zeile darüber. Nimm Leerzeichen, immer zwei je Stufe.

Der Editor unterstreicht `gegenstände.glücksbringer` rot: Das Hufeisen gibt es noch nicht.

## Schritt 2: Ein eigener Gegenstand

Weiter oben, unter die Zeilen mit `merker`:

```
gegenstand glücksbringer "Altes Hufeisen"
  wie gegenstände.kristall
  gewicht 20
  preis 50
  genus sächlich
```

- `wie` nennt ein Vorbild aus dem Spiel. Von ihm kommt alles, was du nicht selbst angibst, hier das Bild.
- `genus` ist das grammatische Geschlecht des Namens, damit das Spiel „**das** Hufeisen“ sagt.

Speichern, im Spiel zum Feld laufen. Das Hufeisen liegt im Gepäck.

**Nicht wundern:** Unter deinem Text erscheint eine gelbe Linie, „Text direkt im Skript“. Das ist nur ein Hinweis. Wie du ihn loswirst, steht in [Texte und Sprachen](Texte-und-Sprachen).

## Schritt 3: Ein neues Haus im Dorf

In `orte/dorf.json` steht der Plan. In Zeile 5 des Plans (ab 0 gezählt) steht ganz rechts ein Wohnhaus `a`. Mach daraus ein `M`:

```
    ",,,......p.M,,,,",
```

Darunter, bei `"gebäude"`, erklärst du das `M`:

```
    "M": {"art": "sonder", "nummer": 2, "name": "Haus des Müllers"},
```

`sonder` heißt: ein eigenes Gebäude. Was darin geschieht, bestimmt dein Skript.

## Schritt 4: Ein Gespräch mit Probe

Oben in `start.abt` einen Merker anlegen. Ein Merker merkt sich eine Zahl, auch im Spielstand. Er beginnt mit 0, also „nein“:

```
merker mehl_bekommen
```

Und im Block `ort dorf` das Gespräch:

```
  gebäude "Haus des Müllers"
    wenn mehl_bekommen
      ausgabe "„Mehr kann ich euch nicht geben“, brummt der Müller."
      zurück 1
    antwort = frage("Der Müller mustert euch. „Was wollt ihr?“", "Um Essen bitten", "Wieder gehen")
    wenn antwort = 1
      held = bester_held(talente.feilschen)
      wenn talentprobe(held, talente.feilschen, 0) > 0
        mehl_bekommen = 1
        gib gegenstände.proviantpaket
        ausgabe format("%s findet die richtigen Worte. Der Müller gibt euch ein Proviantpaket.", name(held))
      sonst
        ausgabe "„Bettler habe ich genug“, knurrt der Müller."
    zurück 1
```

| Zeile | Bedeutung |
|---|---|
| `frage(…)` | zeigt Antworten zur Auswahl und liefert die Nummer der gewählten |
| `bester_held(talente.feilschen)` | der Held mit dem höchsten Wert im Feilschen |
| `talentprobe(held, talent, 0)` | würfelt wie im Spiel. Größer als 0 heißt gelungen. Die 0 ist die Erschwernis |
| `format("%s …", name(held))` | setzt den Namen des Helden in den Text |
| `zurück 1` | beendet den Besuch, die Gruppe steht wieder vor dem Haus |

Speichern, zum neuen Haus laufen, anklopfen.

## Geschafft. Und jetzt?

Du hast die vier Dinge benutzt, aus denen fast jedes Abenteuer besteht: **Stellen**, **Gebäude**, **Merker** und **Proben**.

| Du willst | Lies |
|---|---|
| die Sprache richtig verstehen | [Die Sprache](Die-Sprache) |
| den Keller umbauen | [Karten](Karten) |
| eigene Monster und Begleiter | [Figuren und Dinge](Figuren-und-Dinge) |
| mehrere Orte und Reisen | [Welt und Reisen](Welt-und-Reisen) |
| dein Abenteuer verschicken | [Weitergeben](Weitergeben) |

Tipp: Lies `start.abt` der Vorlage einmal ganz. Sie zeigt Auftrag, Kampf, Truhe, Zauber, Rätsel, Begleiter und ein eigenes Monster, jeweils mit Kommentar.
