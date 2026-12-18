# Welt und Reisen

Ein Abenteuer kann mehr sein als ein Dorf: mehrere **Orte**, **Wege** dazwischen, **Kreuzungen** und Dungeons am Wegesrand. Gereist wird über die Landkarte, wie im Spiel.

Sobald dein Abenteuer einen `ort` hat, gilt nur noch deine eigene Welt. Die Orte der Schicksalsklinge sind dann weg.

## Ein Beispiel

```
dsa_script 0.9
abenteuer "Der Salzpfad"

beginn flomersheim, 8, 4, nord              # Ort, Feld x, y und Blickrichtung

ort flomersheim "Flomersheim", 226, 172     # Name im Skript, Aufschrift, Lage auf der Landkarte
  plan "flomersheim"                        # Stadtplan: orte/flomersheim.json
  stelle 8,5 einmal
    ausgabe "Flomersheim riecht nach frischem Brot."

kreuzung galgenberg "Galgenberg", 238, 185
  ankunft                                   # danach wählt der Spieler den nächsten Weg
    wenn janein("Hier liegt ein altes Grab. Hineingehen?")
      dungeon_betreten grab

weg salzpfad
  von flomersheim nach galgenberg           # beginnt am Wegweiser in Flomersheim
  länge 20                                  # Meilen
  gelände hügel
  stelle 12                                 # nach 12 Meilen
    ausgabe "Ein Wagen liegt im Graben."
  stelle 15
    wenn janein("Am Wegrand liegt ein geschützter Platz. Hier rasten?")
      rastplatz rastplätze.kräuter

dungeon grab "grab"                         # Karte: orte/grab.json
  eingang 0,7,14, nord
  ausgang 0,7,15                            # zurück an die Kreuzung
```

## Die Bausteine

| Block | Bedeutung |
|---|---|
| `ort name "Aufschrift", x, y` | ein Dorf oder eine Stadt mit Stadtplan. x und y sind die Lage auf der Landkarte (320 × 200 Punkte) |
| `kreuzung name "Aufschrift", x, y` | ein Punkt auf der Karte ohne Stadt. Im Block `ankunft` steht, was dort geschieht |
| `weg name` | verbindet zwei Orte oder Kreuzungen |
| `dungeon name "karte"` | ein Dungeon, betreten mit `dungeon_betreten name` |

## Wege

| Zeile im Weg | Bedeutung |
|---|---|
| `von a nach b` | **Pflicht.** Im Ort beginnt der Weg an einem `wegweiser` aus dem Stadtplan. Hat der Ort mehrere, nennt eine Zahl den richtigen: `von flomersheim 2 nach …` |
| `länge 20` | **Pflicht.** Meilen, 1 bis 255 |
| `gelände hügel` | wie schnell und gefährlich: `straße`, `wald`, `hügel`, `gebirge`, `wildnis` |
| `über 230,178, 236,180` | Punkte auf der Karte, über die der Weg führt. Ohne die Zeile eine gerade Linie |
| `stelle 12` | Block: geschieht nach 12 Meilen, auf Hin- und Rückweg. Mit `einmal` nur beim ersten Mal |
| `tempo`, `begegnungen`, `überfälle` | Feinheiten in Prozent, wenn `gelände` nicht reicht |

Nützlich unterwegs:

| Befehl | Wirkung |
|---|---|
| `rastplatz rastplätze.einfach` | schlägt das Lager auf. Mit `.jagd` oder `.kräuter` ist die Suche leichter |
| `umkehren` | die Gruppe geht zurück, woher sie kam |
| `bei weg_gesperrt salzpfad` … `zurück 1` | sperrt den Weg, etwa im Winter |

## Die Landkarte

Die Karte ist die des Spiels oder ein eigenes Bild (320 × 200 Punkte), siehe [Bilder](Bilder). Deine Orte zeichnet das Spiel als rote Punkte ein, die Reise als rote Spur. Namen von Orten und Flüssen malst du selbst ins Bild.

## In den Dungeon und wieder hinaus

- Hinein kommt die Gruppe mit `dungeon_betreten name`: aus einem `gebäude`, einer `stelle` oder einer `ankunft`.
- `ausgang feld` im Dungeon bringt sie zurück: vor das Haus oder an die Kreuzung.

## Zum Nachlesen

Das Beispielabenteuer [suedweg](https://github.com/Ralf1108/Schicksalsschmiede/tree/modularisierung/abenteuer/suedweg) zeigt eine eigene Stadt mit Weg. Ausführlich: [welt.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/welt.md).
