# Die Sprache: DSA Script

Skripte sind Textdateien mit der Endung `.abt`. Das Spiel beginnt immer in `start.abt`.

## Die Regeln in Kürze

- **Einrücken bildet Blöcke.** Was weiter rechts steht, gehört zur Zeile darüber. Nimm Leerzeichen, zwei je Stufe.
- `#` beginnt einen **Kommentar** bis zum Zeilenende.
- **Texte** stehen in `"…"`, wörtliche Rede darin in `„…“`. `\n` beginnt eine neue Zeile. Höchstens 420 Zeichen je Textfenster. Das Spiel zeigt alles in Großbuchstaben.
- **Zahlen** sind ganze Zahlen. „Wahr“ ist alles außer 0.
- `=` am Zeilenanfang **setzt** einen Wert, in einer Bedingung **vergleicht** es.
- `2W6` **würfelt** zwei sechsseitige Würfel.
- `ä` und `ae`, `ö` und `oe`, `ü` und `ue`, `ß` und `ss` sind in Namen gleich.
- Die Reihenfolge der Blöcke in der Datei ist egal.

## Der Kopf

Jedes Abenteuer beginnt so:

```
dsa_script 0.9                        # Pflicht: Fassung der Sprache
abenteuer "Der Keller der Witwe"      # Pflicht: der Titel
stufe 1                               # für Helden ab dieser Stufe, ohne die Zeile 1

beginn dorf, platz, nord              # wo ein neues Spiel beginnt: Ort, Feld, Blickrichtung
```

## Merker: das Gedächtnis der Geschichte

Ein Merker ist eine Zahl oder ein Text mit Namen. Er steht im Spielstand und beginnt mit 0.

```
merker auftrag                        # 0 = noch nicht gefragt, 1 = angenommen
merker preis = 5                      # mit Anfangswert
merker losung = "Rabe"                # oder ein Text
```

```
wenn nicht auftrag
  auftrag = 1
```

Alles, was die Geschichte sich merken muss, braucht einen Merker: Auftrag angenommen, Tür geöffnet, Schatz geholt.

## Blöcke: wann etwas geschieht

Ein Skript besteht aus Blöcken. Jeder Block sagt, **wann** seine Zeilen laufen.

| Block | läuft, wenn |
|---|---|
| `bei neues_spiel` | ein neues Spiel beginnt |
| `ort name "Titel", x, y` | – (fasst alles zu einem Ort zusammen) |
| &nbsp;&nbsp;`stelle brunnen` | die Gruppe dieses Feld betritt, jedes Mal |
| &nbsp;&nbsp;`stelle 10,5 einmal` | nur beim ersten Betreten |
| &nbsp;&nbsp;`gebäude "Name"` | die Gruppe das Haus betritt, mit `einmal` dahinter nur beim ersten Mal |
| `dungeon name "karte"` | – (fasst alles zu einem Dungeon zusammen) |
| &nbsp;&nbsp;`stelle`, `truhe`, `kampftext` | Feld betreten, Truhe öffnen, vor einem Kampf |
| `bei zeit_tag` | ein neuer Tag beginnt |
| `bei dungeon_betreten keller` | die Gruppe den Keller betritt |
| `bei gegenstand_benutzt gegenstände.x` | jemand den Gegenstand benutzt |
| `funktion name(a, b)` | du sie aufrufst: ein eigener Befehl |

Aus `stelle fackel` mit einer Ja-Nein-Frage wird im Spiel:

![Das Spiel fragt, ob die Gruppe die Fackel mitnimmt](bilder/spiel-fackel.png)

Weitere Ereignisse (jede Stunde, jede Kampfrunde, Hebel, Türen, Reisebegegnungen): [ereignisse.md](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/ereignisse.md).

## Bedingungen und Schleifen

```
wenn antwort = 1
  ausgabe "Ihr lauscht."
sonst wenn antwort = 2
  ausgabe "Ihr ruft."
sonst
  ausgabe "Ihr geht weiter."
```

| Anweisung | Bedeutung |
|---|---|
| `wenn` … `sonst wenn` … `sonst` | Bedingung |
| `und`, `oder`, `nicht` | verknüpfen: `wenn auftrag und nicht ring_gefunden` |
| `=`, `!=`, `<`, `>`, `<=`, `>=` | vergleichen, `=` und `!=` auch Texte: `wenn eingabe_text() = "Rabe"`. Groß und klein zählt nicht, genau vergleicht `exakt_gleich(a, b)` |
| `+ - * / %` | rechnen, `+` verbindet auch Texte |
| `wahr`, `falsch` | Ja und Nein: `tür_offen = wahr` |
| `für jeden held` | Schleife über alle lebenden Helden |
| `held.le`, `held.ae`, `held.talent[talente.klettern]` | Wert eines Helden: mit Punkt an dem Namen, der den Helden hält, hier `held` |
| `für i von 1 bis 3` | Schleife mit Zähler |
| `solange bedingung` | Schleife, solange etwas gilt |
| `zurück` | beendet den Block |
| `bleibt_draußen` | im `gebäude`: beendet den Block, die Gruppe geht nicht hinein |

## Befehle

Steht ein Befehl allein in der Zeile, sind die Klammern freiwillig. Brauchst du sein Ergebnis, müssen sie sein:

```
schaden held, 2                       # Befehl ohne Ergebnis
wenn gib(gegenstände.fackel)          # mit Ergebnis: 1 = angenommen
  ausgabe "Ihr nehmt die Fackel mit."
```

Die wichtigsten stehen unter [Befehle](Befehle).

## Namen des Spiels

Alles, was das Spiel kennt, hat einen festen Namen in einer Gruppe:

| Gruppe | Beispiel |
|---|---|
| `gegenstände.` | `gegenstände.seil`, `gegenstände.heiltrank` |
| `talente.` | `talente.klettern`, `talente.sinnesschärfe` |
| `zauber.` | `zauber.odem_arcanum` |
| `eigenschaften.` | `eigenschaften.gewandtheit` |
| `monster.` | `monster.oger`, `monster.skelett_stufe_1` |
| `gesichter.` | `gesichter.alte_frau` (Porträts) |
| `bilder.` | `bilder.herberge` (Ortsbilder) |

Du musst sie nicht auswendig wissen: Tippe `gegenstände.` und der Editor zeigt alle, mit Bild und Werten. Die ganze Liste: [namen.md](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/namen.md).

Mit `nenne` gibst du einem Ding einen eigenen Namen:

```
nenne endgegner = monster.oger
```

## Werte in Texte setzen

Mit `+` hängst du Texte und Zahlen aneinander, mit `format` setzt du sie in einen fertigen Satz:

```
held = erster_held()
ausgabe "Hallo " + name(held) + "!"
ausgabe format("%s hat %d Dukaten gefunden.", name(held), 5)
```

`%s` nimmt einen Text, `%d` eine Zahl, der Reihe nach.

## Eigene Befehle

Was du öfter brauchst, wird eine Funktion:

```
funktion witwe(satz)
  gesicht gesichter.alte_frau
  dialog mit_gesicht, "Witwe Alruna", satz
```

Aufruf: `witwe "„Habt Dank!“"`.

## Rezepte

Hier verrechnet man sich leicht. Darum gibt es fertige Befehle:

| Aufgabe | So |
|---|---|
| 15 Dukaten geben | `gib_geld dukaten(15)` |
| 5 Silber verlangen | `wenn bezahle(silber(5))` … `sonst` zu wenig Geld |
| Gegenstand abgeben | `wenn nimm_gruppe(gegenstände.weinflasche)` … `sonst` niemand hat einen |
| Irgendein Held schafft es | `held = gruppenprobe(talente.sinnesschärfe, 0)`, dann `wenn held >= 0` |
| Jeder Held muss es schaffen | `für jeden held` und darin `wenn nicht talentprobe(held, talente.klettern, 2)` |
| Der Beste versucht es | `talentprobe(bester_held(talente.feilschen), talente.feilschen, 0)` |
| Nachts | `wenn stunde() >= 20 oder stunde() < 6` |
| Zeit vergeht | `zeit stunden(2)` |
| Frist von 7 Tagen | beim Auftrag `auftrag_tag = heute()`, später `wenn heute() - auftrag_tag > 7` |
| Das Abenteuer endet | `abenteuer_ende "Ihr habt es geschafft!"` |

1 Dukat = 10 Silber = 100 Heller. Ohne `dukaten()` oder `silber()` rechnet das Spiel in Hellern.

## Truhen

```
inhalt schatz = gegenstände.starker_heiltrank, gegenstände.dietriche

dungeon keller "keller"
  eingang eingang, nord
  truhe schatz
    schloss 3                         # Erschwernis beim Knacken
    inhalt schatz
    geld dukaten(1W6) + silber(5)     # auch gewürfelt, ohne dukaten() oder silber() in Hellern
    ap 5                              # Abenteuerpunkte
```

Alle Zeilen in der Truhe sind freiwillig. Mit einem Block `beute` statt `inhalt` bestimmst du selbst, was beim Öffnen geschieht.

**Ausführlich:** [sprache.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/sprache.md)
