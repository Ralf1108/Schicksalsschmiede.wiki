# Schicksalsschmiede: eigene Abenteuer für die Schicksalsklinge

Du kennst **Das Schwarze Auge: Die Schicksalsklinge** (1992) und willst ein eigenes Abenteuer dafür schreiben? Dieses Wiki zeigt, wie das geht. Programmieren musst du dafür nicht können.

## Zwei Wege, dasselbe Ergebnis

**Mit VS Code** und der Erweiterung „DSA Script“: der bequemste Weg. Das Spiel läuft in einem eigenen Fenster daneben, du speicherst, und die Änderung ist im Spiel. Der Editor kennt alle Namen des Spiels: Tippst du `monster.`, zeigt er die Monster mit Figur und Werten. → [Schnellstart](Schnellstart)

![VS Code mit einem Abenteuer: links die Ordner, in der Mitte das Skript, rechts die Hilfe zur Höhlenspinne mit ihrer Figur und ihren Werten](bilder/vscode-editor.png)

**Im Browser**, ohne etwas zu installieren: links das Spiel, rechts der Editor mit allen Dateien deines Abenteuers. Hier zeigt der Editor gerade die Stelle, die im Spiel läuft. → [Im Browser](Im-Browser)

![Im Browser: links das Spiel mit der Frage nach der Fackel, rechts der Editor mit genau dieser Stelle im Skript](bilder/browser-spiel-und-editor.png)

## So funktioniert es

Ein Abenteuer ist ein **Ordner mit Textdateien**:

- ein **Skript** in einfachen deutschen Sätzen: was geschieht, wenn die Gruppe ein Feld betritt, ein Haus besucht oder eine Truhe öffnet,
- **Karten**, aus Zeichen gemalt: `#` ist eine Wand, `.` ein Gang,
- auf Wunsch eigene **Bilder** als PNG.

Kampf, Magie, Helden, Läden und Reisen bringt das Spiel mit. So sieht ein Stück Skript aus:

```
stelle fackel
  wenn janein("Neben der Treppe liegt eine alte Fackel. Nehmt ihr sie mit?")
    gib gegenstände.fackel
```

Im Spiel wird daraus die Frage aus dem Bild oben: „Neben der Treppe liegt eine alte Fackel. Nehmt ihr sie mit?“

## Der schnellste Weg

1. **[Schnellstart](Schnellstart):** Spiel, Editor und Erweiterung einrichten. Zehn Minuten.
2. **[Dein erstes Abenteuer](Erstes-Abenteuer):** die Vorlage in vier kleinen Schritten umbauen.
3. **[Weitergeben](Weitergeben):** als ZIP an Freunde schicken, im Browser spielen.

Ganz ohne Installation? Der [Editor im Browser](Im-Browser) genügt zum Ausprobieren.

## Alle Seiten

| Seite | Inhalt |
|---|---|
| [Schnellstart](Schnellstart) | einrichten und das erste Mal starten |
| [Dein erstes Abenteuer](Erstes-Abenteuer) | Schritt für Schritt: Fundstück, Gegenstand, Haus mit Gespräch |
| [Aufbau eines Abenteuers](Aufbau-eines-Abenteuers) | welche Datei wofür da ist |
| [Die Sprache](Die-Sprache) | DSA Script: Regeln, Bedingungen, Merker |
| [Befehle](Befehle) | die wichtigsten Befehle auf einer Seite |
| [Karten](Karten) | Stadtplan und Dungeon zeichnen, Türen, Truhen, Kämpfe |
| [Welt und Reisen](Welt-und-Reisen) | Orte, Wege, Kreuzungen, Landkarte |
| [Figuren und Dinge](Figuren-und-Dinge) | eigene Gegenstände, Begleiter, Monster |
| [Bilder](Bilder) | eigene Ortsbilder, Porträts, Gegenstände, Wände |
| [Texte und Sprachen](Texte-und-Sprachen) | Texte sammeln und übersetzen |
| [Prüfen und Testen](Prüfen-und-Testen) | Fehler finden, ohne alles durchzuspielen |
| [Im Browser](Im-Browser) | schreiben und spielen ohne Installation |
| [Weitergeben](Weitergeben) | dein Abenteuer als ZIP |
| [Grenzen](Grenzen) | was noch nicht geht |
| [Fragen und Probleme](Fragen-und-Probleme) | wenn etwas klemmt |

## Gut zu wissen

- **Du brauchst das Originalspiel**, deutsche Fassung V3.02, zum Beispiel [Realms of Arkania 1+2 bei GOG](https://www.gog.com/game/realms_of_arkania_1_2). Die Neuauflage von 2013 passt nicht. Bilder, Musik und Daten des Spiels sind hier nicht enthalten.
- Die Sprache heißt **DSA Script** und trägt die Nummer 0.9: Sie ist eine Vorabfassung und kann sich noch ändern.
- Inoffizielles Fanprojekt, nicht von den Rechteinhabern des Spiels.
- Die ausführliche Anleitung mit allen Einzelheiten liegt im Repo: [docs/dsa-script](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/README.md).
