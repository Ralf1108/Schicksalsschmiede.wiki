# Figuren und Dinge: Gegenstände, Begleiter, Monster

Das Prinzip ist immer gleich:

1. Du nennst mit `wie` ein **Vorbild** aus dem Spiel.
2. Du schreibst nur auf, was **anders** ist.
3. Alles Übrige kommt vom Vorbild.

## Eigene Gegenstände

```
gegenstand feuerauge "Feuerauge"       # Name im Skript, Name im Spiel
  wie gegenstände.kristall             # Pflicht: Bild, Art und Werte von diesem Gegenstand
  gewicht 3                            # Unzen
  preis 9000                           # Heller
  genus sächlich                       # „das Feuerauge“: männlich, weiblich oder sächlich
  benutzbar                            # Benutzen fragt dein Skript

bei gegenstand_benutzt gegenstände.feuerauge
  ausgabe "Das Feuerauge glüht in der Hand."
```

Danach heißt er `gegenstände.feuerauge` und geht überall, wo ein Gegenstand des Spiels geht: `gib`, `nimm_gruppe`, in Truhen, als Beute.

- Ein Schwert als Vorbild gibt eine **Waffe** mit eigenem Namen, eine Rüstung eine Rüstung.
- Ein eigenes **Bild** (16 × 16) bekommt er mit `icon ressourcen.name`, siehe [Bilder](Bilder).
- Der Name darf höchstens 25 Zeichen haben.
- Händler führen eigene Gegenstände nicht. Verkaufen kann man sie.

## Eigene Begleiter

Ein Begleiter reist mit und kämpft selbst, auf dem siebten Platz der Gruppe.

```
begleiter knecht "Jorgen"              # Name im Skript, Name im Spiel
  wie vorlagen.thorwaler               # Pflicht: Talente, Zauber und Ausrüstung von dieser Vorlage
  gesicht gesichter.junger_mann        # Pflicht: das Porträt
  stufe 2
  le 30                                # Lebensenergie
  mu 14                                # Mut, ebenso kl, ch, ff, ge, in, kk
  kk 15
```

| Befehl | Wirkung |
|---|---|
| `begleiter_kommt(begleiter.knecht)` | er schließt sich an. 0 = der Platz ist schon besetzt |
| `begleiter_da(begleiter.knecht)` | 1 = er ist dabei |
| `begleiter_geht "Lebt wohl!"` | er geht, mit diesem Abschied |

Vorlagen sind die sechs Begleiter des Spiels: `vorlagen.jägerin`, `vorlagen.streunerin`, `vorlagen.magier`, `vorlagen.kriegerin`, `vorlagen.thorwaler`, `vorlagen.streuner`.

## Eigene Monster

```
monster spinnenmutter "Spinnenmutter"
  wie monster.höhlenspinne_stufe_2     # Pflicht: Figur, Angriffe und Zauber von diesem Monster
  le 3W6+18                            # Lebensenergie, gewürfelt
  at 10                                # Attacke
  pa 5                                 # Parade
  rs 3                                 # Rüstungsschutz
  tp 1W6+3                             # Trefferpunkte eines Schlags
  ap 20                                # Abenteuerpunkte beim ersten Sieg
  genus weiblich                       # „die Spinnenmutter greift an“
  beute gegenstände.amulett_einfach    # liegt nach dem Sieg bereit, mehrere mit Komma
```

In der Karte steht es wie die Monster des Spiels in einem Kampf: `"gegner": ["monster.spinnenmutter"]`.

- Ohne Zeile gilt der Wert des Vorbilds.
- **Nicht möglich** sind eigene Figuren im Kampf: Das Monster sieht aus wie sein Vorbild.
- Welche Monster es gibt, zeigt der Editor nach `monster.`, mit Figur und Werten.

## Was ist `genus`?

Das Spiel bildet seine Sätze selbst: „**der** Ogerfürst greift an“, „Ihr findet **ein** Amulett“. Dafür braucht es das grammatische Geschlecht des Namens. Ohne die Zeile gilt das des Vorbilds, und aus einem Oger als Vorbild für „Spinnenkönigin“ würde „der Spinnenkönigin“.

## Helden mitbringen

Beim Start eines Abenteuers bietet das Spiel **HELDEN ÜBERNEHMEN** an: Helden aus einem beendeten Abenteuer oder aus einem Spielstand der Schicksalsklinge, mit Erfahrung, Ausrüstung und Geld. Der Spielstand wird nur gelesen.

Nach dem Abenteuer geht es zurück. Ort und Fortschritt der Schicksalsklinge bleiben, die Helden sind so stark wie am Ende des Abenteuers:

- **Am Ende des Abenteuers** fragt das Spiel, ob es sie in einen Spielstand der Schicksalsklinge schreiben soll. Den lädt danach auch das Original unter DOSBox. Die alte Datei bleibt als `.BAK` daneben.
- **Oder später** in unserer Schicksalsklinge beim Laden **HELDEN ZURÜCKHOLEN** wählen. In VS Code startet sie der Befehl **Schicksalsklinge spielen**.

Für welche Helden dein Abenteuer gedacht ist, sagt eine Zeile in `start.abt`:

```
stufe 3
```

Zu schwache Helden nennt das Spiel beim Start, spielen dürfen sie trotzdem. [Einzelheiten](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/gegenstaende-figuren.md#helden-mitbringen)

## Gegenstände ins nächste Abenteuer mitnehmen

Endet ein Abenteuer mit `abenteuer_ende`, legt das Spiel die Gruppe ab. Ein anderes Abenteuer kann sie beim Start mit **HELDEN ÜBERNEHMEN** aufnehmen, mit allem, was sie trägt, auch mit eigenen Gegenständen. So entstehen Fortsetzungen.

**Ausführlich:** [gegenstaende-figuren.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/gegenstaende-figuren.md)
