# Die wichtigsten Befehle

Eine Auswahl für den Alltag. **Alle** Befehle mit allen Angaben: [befehle.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/befehle.md). Im Editor erklärt die Maus über einem Befehl, was er tut, meist mit Beispiel.

„Held“ ist immer eine Zahl: sein Platz in der Gruppe, 0 bis 6. -1 heißt „keiner“.

## Text und Fragen

| Befehl | Wirkung |
|---|---|
| `ausgabe text` | zeigt einen Text und wartet auf eine Taste |
| `janein(frage)` | Frage mit Ja und Nein, 1 = ja |
| `frage(frage, antwort1, antwort2, …)` | Auswahl, Ergebnis ab 1, -1 = abgebrochen |
| `eingabe(frage, stellen)` | der Spieler tippt eine Zahl, -1 = abgebrochen |
| `gesicht gesichter.alte_frau` | lädt ein Porträt für das nächste Gespräch |
| `dialog mit_gesicht, name, text, antworten …` | Gespräch mit Porträt, mit oder ohne Antworten |
| `format(vorlage, werte …)` | setzt Werte in `%s` (Text) und `%d` (Zahl) ein |

![Eine Frage mit zwei Antworten im Spiel](bilder/spiel-frage.png)

```
antwort = frage("Was tut ihr?", "Still stehen und lauschen", "Laut rufen")
```

## Proben und Zufall

| Befehl | Wirkung |
|---|---|
| `talentprobe(held, talent, erschwernis)` | würfelt eine Talentprobe. Als Bedingung reicht sie allein: `wenn talentprobe(...)` heißt „wenn sie gelingt“. Erschwernis 0 = normal, höher = schwerer |
| `war_patzer()` | nach einer Probe: war sie ein Patzer? Am besten im `sonst` fragen |
| `eigenschaftsprobe(held, eigenschaft, erschwernis)` | ebenso auf Mut, Klugheit, Körperkraft … |
| `zauberprobe(held, zauber, erschwernis)` | ebenso auf einen Zauber |
| `gruppenprobe(talent, erschwernis)` | die Helden versuchen es der Reihe nach. Ergebnis: der erste, dem es gelingt, sonst -1 |
| `zauberkosten(zauber, 0)` | Astralpunkte, die der Zauber kostet (mit 1: die halben, für misslungene) |
| `zufall(6)` | Zahl von 1 bis 6 |
| `2W6+3` | würfelt |

## Helden

| Befehl | Wirkung |
|---|---|
| `erster_held()` | der erste handlungsfähige Held |
| `bester_held(talent)` | der Held mit dem höchsten Wert in diesem Talent |
| `wähle_held(frage)` | der Spieler wählt, -1 = abgebrochen |
| `name(held)` | Name des Helden |
| `kann_zaubern(held)` | 1 = Hexe, Druide, Magier oder Elf |
| `schaden held, punkte` | Held verliert Lebenspunkte |
| `heilung held, punkte` | Held erhält Lebenspunkte |
| `schaden_gruppe punkte`, `heilung_gruppe punkte` | ebenso für alle |
| `astral_verlust held, punkte` | Held verliert Astralpunkte |
| `ap held, punkte`, `ap_jeder punkte` | Abenteuerpunkte |
| `wer.le`, `wer.ae`, `wer.stufe`, `wer.talent[talente.klettern]` | Werte eines Helden lesen: Lebenspunkte, Astralpunkte, Stufe, ein Talent. `wer` ist der Name, der den Helden hält, etwa aus `für jeden wer` |

## Gegenstände und Geld

| Befehl | Wirkung |
|---|---|
| `gib(gegenstand)` | die Gruppe erhält einen Gegenstand, 1 = angenommen |
| `nimm_gruppe(gegenstand)` | nimmt der Gruppe einen ab, 1 = abgegeben, 0 = niemand hat ihn |
| `nimm_held(held, gegenstand)` | nimmt ihn einem bestimmten Helden ab, 1 = abgegeben, 0 = er hat ihn nicht |
| `leere_platz(held, plätze.kopf)` | nimmt weg, was der Held dort trägt, egal was es ist |
| `anzahl_gruppe(gegenstand)` | wie viele Stück die Gruppe hat |
| `besitzer(gegenstand)` | der erste Held, der ihn trägt, sonst -1 |
| `gib_geld dukaten(2)` | Geld geben (mit Minus: nehmen) |
| `bezahle(silber(5))` | zieht Geld ab, 1 = bezahlt, 0 = zu wenig |
| `geld()` | Geld der Gruppe in Hellern |

## Kampf

| Befehl | Wirkung |
|---|---|
| `kampf(kämpfe.name)` | beginnt einen Kampf aus der Karte und liefert den Ausgang: `wenn kampf(kämpfe.räuber) = kampfausgang.gewonnen`, auch `.verloren` und `.geflohen` |

Kämpfe auf einem Feld im Dungeon beginnen von selbst, siehe [Karten](Karten#kämpfe).

## Ort wechseln

| Befehl | Wirkung |
|---|---|
| `dungeon_betreten keller` | die Gruppe betritt den Dungeon an seinem Eingang |
| `dungeon_verlassen` | zurück dorthin, wo sie ihn betrat |
| `springe feld, blick` | stellt die Gruppe auf ein Feld des Dungeons, auch auf einer anderen Ebene |
| `kartenfeld_setze x, y, kartenarten.gang` | ändert ein Feld der Karte, etwa: Geheimwand öffnet sich |
| `auf_karte kreuzung` | stellt die Gruppe an eine Kreuzung der Landkarte |

## Zeit

| Befehl | Wirkung |
|---|---|
| `zeit stunden(2)` | lässt Zeit vergehen, auch `minuten()` und `tage()` |
| `stunde()` | Uhrzeit, 0 bis 23 |
| `heute()` | fortlaufende Nummer des Tages, für Fristen |
| `jahreszeit()` | zum Vergleich mit `jahreszeiten.winter` |

## Bild und Ton

| Befehl | Wirkung |
|---|---|
| `bild bilder.herberge` | zeigt ein großes Bild, bis `bild_ende` |
| `musik musikstücke.kampf` | wechselt die Musik |
| `klang klänge.…` | spielt ein Geräusch |

## Ende

| Befehl | Wirkung |
|---|---|
| `abenteuer_ende text` | zeigt den Text, das Abenteuer ist zu Ende |

## Ein Beispiel mit allem

Aus der Vorlage: ein Zauber an einer Stelle im Dungeon.

```
  stelle zeichen
    wenn zeichen_gelesen
      ausgabe "Die Zeichen sind erloschen."
      zurück
    antwort = frage("An der Wand glimmen Zeichen.", "Odem Arcanum wirken", "Berühren", "Weitergehen")
    wenn antwort = 1
      held = wähle_held("Wer zaubert?")
      wenn held = -1
        zurück
      wenn nicht kann_zaubern(held)
        ausgabe format("%s versteht nichts von Magie.", name(held))
        zurück
      wenn zauberprobe(held, zauber.odem_arcanum, 0)
        astral_verlust held, zauberkosten(zauber.odem_arcanum, 0)
        zeichen_gelesen = 1
        ausgabe format("%s deutet die Zeichen: ein Heiltrank liegt in der Nische.", name(held))
        gib gegenstände.heiltrank
      sonst
        astral_verlust held, zauberkosten(zauber.odem_arcanum, 1)
        ausgabe format("%s findet nichts.", name(held))
    sonst wenn antwort = 2
      held = erster_held()
      schaden held, würfle(1, 6)
      ausgabe format("Die Zeichen brennen! %s zuckt zurück.", name(held))
```
