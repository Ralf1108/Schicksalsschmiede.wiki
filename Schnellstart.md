Für Windows. Du brauchst drei Dinge, kein Git und keinen Compiler.

## 1. Einrichten (einmal)

1. **Das Spiel:** [Realms of Arkania 1+2 bei GOG](https://www.gog.com/game/realms_of_arkania_1_2) installieren. Nötig ist die deutsche Fassung V3.02, nicht die Neuauflage von 2013.
2. **VS Code:** den kostenlosen Editor von [code.visualstudio.com](https://code.visualstudio.com/) installieren.
3. **Die Erweiterung:** die Datei `dsa-script-….vsix` von der [Release-Seite](https://github.com/Ralf1108/Schicksalsschmiede/releases/latest) laden. In VS Code **Strg+Umschalt+P** drücken, `VSIX` tippen, „Erweiterungen: Aus VSIX installieren“ (englisch „Extensions: Install from VSIX…“) wählen und die Datei nehmen.

In der Erweiterung steckt alles: das Spiel in der neuen Fassung, die Prüfung, eine Vorlage und Beispiele.

## 2. Ein Abenteuer anlegen

1. **Strg+Umschalt+P**, `Neues Abenteuer` tippen, Enter.
2. Einen Titel eingeben, zum Beispiel `Mein Abenteuer`.
3. Den Ordner wählen. Vorgeschlagen wird der, der gerade in VS Code offen ist.

Du bekommst eine Kopie der Vorlage „Der Keller der Witwe“. Sie ist sofort spielbar: ein Dorf, ein Auftrag, ein Keller mit Spinnen, eine Truhe, ein Rätsel.

## 3. Spielen

1. `start.abt` ist schon offen. **F5** drücken oder oben rechts auf **▶** klicken.
2. Im Spiel „Neu beginnen“ wählen. Du stehst im Dorf Birkenau.
3. Das Spielfenster neben VS Code schieben (Windows-Taste und Pfeiltaste).

Findet die Erweiterung dein Spiel nicht, fragt sie nach dem Ordner. Später geht das mit Strg+Umschalt+P, `Spielordner wählen`.

## 4. Ändern und sofort sehen

Das Spiel bleibt offen. Ändere einen Text in `allgemein/texte_de.json`, drück **Strg+S**, und das Spiel lädt dein Abenteuer neu. In der Ortszeile steht kurz „NEU GELADEN.“

## Die wichtigsten Tasten in VS Code

| Taste | Wirkung |
|---|---|
| **F5** | Spiel starten, Umschalt+F5 beendet es |
| **Strg+S** | speichern, prüfen, im Spiel neu laden |
| **Strg+Leertaste** | zeigt, was an dieser Stelle möglich ist. Noch einmal drücken klappt daneben die Hilfe mit Bild und Werten auf |
| **Maus über ein Wort** | erklärt es, bei Befehlen mit Beispiel |
| **F12** | springt dorthin, wo ein Name herkommt |
| **F2** | benennt einen Text, Namen oder ein Bild überall um |
| **Strg+Umschalt+P**, dann `DSA` | alle Befehle der Erweiterung |

![Hilfe unter der Maus: Werte und Figur der Höhlenspinne](bilder/hilfe-monster.png)

*Die Maus über `monster.höhlenspinne_stufe_2`: Figur, Beschreibung und Kampfwerte, gelesen aus deinem eigenen Spiel.*

![Vorschlagsliste mit Hilfe zum markierten Gegenstand](bilder/vorschlaege.png)

*Nach `gegenstände.` schlägt der Editor alle Gegenstände vor, daneben Bild, Gewicht und Preis.*

## Erst mal nur ansehen?

- Strg+Umschalt+P, `Beispiel öffnen`: fertige Abenteuer zum Lesen und Spielen, etwa „Die Mühle am Schwarzbach“ mit Dorf, Weg, Dungeon und vier Enden.
- Strg+Umschalt+P, `Einführung öffnen`: die ersten Schritte direkt in VS Code.
- Ohne Installation: der [Editor im Browser](Im-Browser).

**Weiter:** [Dein erstes Abenteuer](Erstes-Abenteuer)
