# Prüfen und Testen

## Die Prüfung

Bei jedem Speichern prüft der Editor dein ganzes Abenteuer, in VS Code und im Browser. Du musst nichts dafür tun.

- **Fehler** (rot): Das Abenteuer startet so nicht. Die Meldung nennt Datei und Zeile und oft gleich die Lösung:
  ```
  start.abt, Zeile 43: unbekannt: talente.feilshen. Meinst du talente.feilschen?
  ```
- **Hinweise** (gelb): nur verdächtig. Lies sie und entscheide selbst.

Was die Prüfung findet, ohne dass jemand spielt:

| Sie meldet | Beispiel |
|---|---|
| Tippfehler in Namen und Befehlen | `gegenstände.sail` |
| fehlende Texte, Bilder, Karten | `texte.ankunft` steht nicht in `texte_de.json` |
| Fehler in Karten | Gebäude ohne Straße davor, Kampf auf einer Wand |
| Unerreichbares | eine Truhe, zu der kein Weg führt |
| Unbenutztes | ein Merker, den niemand liest. Ein Feld mit Namen, das nichts bewirkt |
| Bilder | falsche Größe, zu viele Farben |
| fehlende Übersetzungen | Text fehlt in `texte_en.json` |

Führt zu einer Truhe absichtlich kein Weg, weil erst ein Hebel die Wand öffnet, sagst du das mit `ohne_weg` im Block. Dann entfällt der Hinweis.

## Das Protokoll: zusehen, was geschieht

In VS Code steht beim Spielen im Ausgabefenster „DSA Script“, was dein Abenteuer gerade tut: jedes Ereignis, jede Antwort, jede Probe **mit jedem Würfelwurf**, im Kampf Attacke, Parade und Schaden. Ein Klick auf eine Zeile springt an die Stelle im Skript.

So siehst du sofort, warum eine Probe misslang oder welcher Block gerade lief.

## Schnell an eine Stelle kommen

Zum Ausprobieren musst du nicht jedes Mal von vorn spielen:

- **Speichern im Spiel:** Spielstände funktionieren wie gewohnt, auch nach dem Neuladen deines Abenteuers.
- **Anfang verlegen:** `beginn` vorübergehend auf ein anderes Feld setzen oder in `bei neues_spiel` gleich `dungeon_betreten keller` schreiben.
- **Merker vorbelegen:** `merker auftrag = 1`, um eine spätere Szene zu testen. Danach wieder zurückstellen.

## Automatisch durchspielen (für Fortgeschrittene)

Der Rechner kann dein Abenteuer selbst durchspielen und prüfen, ob es lösbar bleibt. Dafür beschreibst du die Schritte in `andere/loesung.json` (der kürzeste Weg zum Sieg) und `andere/tests.json` (Nebenwege, andere Enden):

```json
{
  "tests": {
    "Müller und Hufeisen": [
      {"stadt": [10, 5], "erwarte": "HUFEISEN"},
      {"proben": "gelingen", "hinein": [11, 5], "antworte": {"WAS WOLLT IHR": "ESSEN"}, "erwarte": "PROVIANTPAKET"}
    ]
  }
}
```

| Angabe | Bedeutung |
|---|---|
| `"stadt": [x, y]` | in der Stadt dorthin laufen |
| `"hinein": [x, y]` | das Haus auf diesem Feld betreten |
| `"geh": [x, y]` | im Dungeon dorthin laufen |
| `"antworte": {"Teil der Frage": "Teil der Antwort"}` | auf Fragen antworten |
| `"proben": "gelingen"` | ab hier gelingt jede Probe. Sonst `"misslingen"`, `"patzer"` oder `"würfeln"` (Anfang) |
| `"kampf": "gewonnen"` | Ergebnis der Kämpfe, oder `"ausspielen"` |
| `"erwarte": "TEXT"` | dieser Text muss erscheinen |

Das Durchspielen braucht bisher das Repo mit Node, die Erweiterung allein kann es nicht. Anleitung: [testen.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/testen.md).
