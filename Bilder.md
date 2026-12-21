# Eigene Bilder

Eigene Bilder sind normale **PNG-Dateien** im Ordner `bilder/` deines Abenteuers. Sie kommen zu denen des Spiels dazu.

## In drei Schritten

1. **Das Bild** in der richtigen Größe als PNG nach `bilder/` legen.
2. **Eintragen:** in `allgemein/ressourcen.json` bekommt es einen Namen.
   ```json
   {
     "tempel_alt": "bilder/tempel_alt.png",
     "feuerauge": "bilder/feuerauge.png",
     "landkarte": "bilder/karte.png"
   }
   ```
3. **Benutzen:** im Skript heißt es `ressourcen.name`.
   ```
   bild ressourcen.tempel_alt
   ```

## Welche Bilder gehen?

| Was | Im Skript | Größe | Farben |
|---|---|---|---|
| **Ortsbild**, etwa beim Betreten eines Hauses | `bild ressourcen.x` | 208 × 135 | höchstens 31 und Schwarz |
| **Porträt** für Gespräche und Begleiter | `gesicht ressourcen.x` | 32 × 32 | werden an die 32 Porträtfarben des Spiels angepasst |
| **Gegenstand** im Gepäck | `icon ressourcen.x` im Block `gegenstand` | 16 × 16, durchsichtig erlaubt | werden an die Farben des Spiels angepasst |
| **Landkarte** | `karte ressourcen.x`, oben im Skript | 320 × 200 | höchstens 31 |
| **Wände** im Dungeon | `wände marmor ressourcen.wand` | ein Ordner mit PNG | siehe unten |
| **Häuser einer Stadt** | `"häuser": "ordner"` im Stadtplan | ein Ordner mit PNG | siehe unten |
| **Ein einzelnes Haus** | Gebäudeart mit `"aussehen"`, siehe [Karten](Karten) | `vorne.png` und `seite.png` (oder `.jpg`), am besten 340 × 230, Haus füllt das ganze Bild | beliebig, Rechtsklick rechnet daraus die 20 Bilder |

Das Spiel von 1992 zeigt 256 Farben auf 320 × 200 Punkten. Darum sind die Bilder klein und die Farben begrenzt.

## So bekommst du Größe und Farben hin

- **Mit einem Malprogramm:** Bild zuschneiden, auf die Größe aus der Tabelle verkleinern, die Farben auf 31 verringern („indizierte Farben“), als PNG speichern. Das geht zum Beispiel mit GIMP, Aseprite oder Paint.NET.
- **In VS Code** (am einfachsten, auch für JPG): Rechtsklick auf das Bild, `Als Spielbild umrechnen`, Art wählen. Daneben entsteht ein passendes PNG, aus `tempel.jpg` wird `tempel.png`.
- **Mit dem Werkzeug aus dem Repo** (braucht Python): `python abenteuer/bild.py ort mein_bild.jpg bilder/tempel_alt.png` schneidet zu, verkleinert und setzt die Farben. Statt `ort` auch `portraet`, `gegenstand` oder `karte`.

Stimmt etwas nicht, sagt die Prüfung genau was: falsche Größe, zu viele Farben, Datei fehlt.

## Im Editor

- Nach `ressourcen.` schlägt der Editor deine Bilder vor.
- Die Maus über dem Namen zeigt das Bild.
- Im Browser-Editor ziehst du ein Bild einfach in den Editor, es landet in `bilder/`.

## Für Fortgeschrittene

- **Wände im Dungeon:** eigene Wandbilder als PNG in einem Ordner, zum Beispiel `bilder/wand/`. Das Beispiel [sonnenkoenig](https://github.com/Ralf1108/Schicksalsschmiede/tree/modularisierung/abenteuer/sonnenkoenig) zeigt es. Einzelheiten: [bilder-technik.md](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/bilder-technik.md).
- **Aussehen einer Stadt:** Häuser, Himmel und Boden als eigener Satz von PNG. Zahl und Größe der Bilder sind fest. Einzelheiten: [bilder.md](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/bilder.md#bildersatz-einer-stadt).

## Was nicht geht

- Eigene Ortsbilder bewegen sich nicht. Die des Spiels haben bewegte Teile wie Flammen.
- Eigene Figuren im Kampf gibt es nicht.
- **Bilder aus dem Originalspiel darfst du nicht weitergeben.** Für ein Abenteuer zum Verschicken brauchst du selbst gemachte Bilder.
