# Aufbau eines Abenteuers

Ein Abenteuer ist ein Ordner. Die Unterordner sind fest, die Namen deiner eigenen Dateien darin sind frei.

```
mein_abenteuer/
  start.abt                  die Geschichte: hier beginnt alles
  skripte/                   weitere Skripte, wenn start.abt zu lang wird
  orte/
    dorf.json                Stadtplan
    keller.json              Dungeonkarte mit Türen und Kämpfen
  allgemein/
    texte_de.json            alle Texte
    texte_en.json            Übersetzung, freiwillig
    namen.json               Namen von Orten, Häusern, Personen
    ressourcen.json          eigene Bilder, freiwillig
  bilder/                    eigene PNG, freiwillig
  andere/                    Lösung und Tests zum automatischen Durchspielen, freiwillig
  meta/                      schreiben die Werkzeuge, hier änderst du nichts
```

## Wer macht was?

| Datei | sagt | Beispiel |
|---|---|---|
| **Skript** (`.abt`) | was **geschieht** | „Wer das Feld betritt, findet eine Fackel.“ |
| **Karte** (`orte/*.json`) | was **da ist** | Wände, Gänge, Häuser, Türen, wo welcher Kampf wartet |
| **Texte** (`allgemein/texte_de.json`) | was das Spiel **sagt** | „Modriger Geruch schlägt euch entgegen.“ |

Skript und Karte gehören zusammen. Im Skript steht, welche Karte zu welchem Ort gehört:

```
ort dorf namen.birkenau, 200, 150     # ein Ort auf der Landkarte
  plan "dorf"                         # sein Stadtplan: orte/dorf.json

dungeon keller "keller"               # ein Dungeon, Karte: orte/keller.json
  eingang eingang, nord
```

## Das kleinste Abenteuer

Zwei Dateien reichen. `start.abt`:

```
dsa_script 0.9
abenteuer "Der Händler am Brunnen"

beginn dorf, platz, nord

merker geholfen

ort dorf "Birkenau", 200, 150
  plan "dorf"
  stelle brunnen
    wenn nicht geholfen
      wenn janein("„Räuber haben mein Seil gestohlen! Habt ihr eins für mich?“")
        wenn nimm_gruppe(gegenstände.seil)
          geholfen = 1
          gib_geld dukaten(2)
          ausgabe "„Habt Dank!“ Der Händler drückt euch zwei Dukaten in die Hand."
        sonst
          ausgabe "Keiner von euch hat ein Seil."
```

Und `orte/dorf.json`, der Plan dazu:

```json
{
  "plan": [
    ",,,,,,,,,,,,,,,,",
    ",,,,,,,,,,,,,,,,",
    ",,,,a.b,,,,,,,,,",
    ",,,,,.,,,,,,,,,,",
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
    "H": {"art": "herberge", "name": "Zur alten Birke"},
    "K": {"art": "krämer", "name": "Krämerladen"},
    "T": {"art": "kneipe", "name": "Zum trockenen Krug"}
  },
  "haustür": ["„Wir kaufen nichts!“", "Niemand öffnet."],
  "gerüchte": ["Am Brunnen steht seit Tagen ein Händler."]
}
```

Herberge, Krämer und Kneipe funktionieren sofort wie im Spiel: übernachten, einkaufen, Gerüchte hören.

## Wie plane ich ein Abenteuer?

1. **Die Geschichte** in ein paar Sätzen aufschreiben: Anfang, Aufgabe, Ende.
2. **Orte** festlegen: ein Dorf, ein Dungeon? Mehrere Orte mit Wegen dazwischen?
3. **Karten** zeichnen, erst grob. Felder, an denen etwas geschieht, bekommen einen Namen.
4. **Merker** überlegen: Was muss das Spiel sich merken? Auftrag angenommen, Schlüssel gefunden, Rätsel gelöst.
5. **Skript** schreiben, Stück für Stück, und nach jedem Stück im Spiel ansehen.
6. **Prüfen** und einmal ganz durchspielen.

Für größere Abenteuer: Jeder Ort bekommt eine eigene Datei in `skripte/`, `start.abt` lädt sie mit `lade "thorwal"`.

**Weiter:** [Die Sprache](Die-Sprache)
