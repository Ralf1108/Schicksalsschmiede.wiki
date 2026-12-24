## Einrichten

**„Der Ordner der Schicksalsklinge ist nicht gefunden“**
Die Erweiterung sucht im üblichen Ordner von GOG. Liegt dein Spiel woanders: Strg+Umschalt+P, `Spielordner wählen`, und den Ordner mit der Datei `SCHICK.DAT` angeben.

**Welche Fassung des Spiels brauche ich?**
Die deutsche Fassung V3.02 von 1992, wie sie GOG als „Realms of Arkania 1+2“ verkauft. Die Neuauflage von 2013 ist ein anderes Spiel und passt nicht.

**Windows oder der Virenschutz warnt vor dem Spiel**
Das Programm ist nicht signiert. Der [Quelltext](https://github.com/Ralf1108/Schicksalsschmiede) ist offen.

**VS Code ist englisch**
Deutsch wird es mit dem „German Language Pack“ (Strg+Umschalt+X, `German` suchen). Nötig ist das nicht, die Befehle dieser Erweiterung sind deutsch.

**F5 tut nichts**
Ist der Ordner deines Abenteuers in VS Code geöffnet (Datei → Ordner öffnen) und liegt `start.abt` darin ganz oben? Fragt VS Code, ob du den Autoren des Ordners vertraust: Ja.

**Geht das auch unter Linux oder auf dem Mac?**
Die Erweiterung bringt das Spiel nur für Windows mit. Der [Editor im Browser](Im-Browser) läuft überall.

## Beim Schreiben

**Rote Linie, das Spiel lädt nicht neu**
Ein Fehler. Die Maus über der Linie oder das Fenster „Probleme“ (Strg+Umschalt+M) sagt, was fehlt. Oft ist es die Einrückung oder ein vertippter Name.

**Gelbe Linie**
Ein Hinweis, das Abenteuer läuft trotzdem. Häufig: „Text direkt im Skript“, siehe [Texte und Sprachen](Texte-und-Sprachen).

**Meine Änderung ist nicht im Spiel**
- Gespeichert? Erst Strg+S lädt neu.
- Das Spiel lädt an der nächsten ruhigen Stelle neu: in einem Ort oder Dungeon, nicht mitten im Kampf oder in einem Gespräch. In der Ortszeile steht dann kurz „NEU GELADEN.“
- Eine `stelle … einmal` läuft nur beim ersten Mal. War die Gruppe schon dort, beginn ein neues Spiel.
- Merker stehen im Spielstand. Ein alter Spielstand kennt deinen alten Stand der Geschichte.

**Wie finde ich den Namen eines Gegenstands, Monsters, Zaubers?**
Tippe die Gruppe und einen Punkt, etwa `gegenstände.`, und der Editor zeigt alle. Die Vorlage hat dazu die Datei `skripte/spielressourcen.abt` zum Stöbern.

**Welche Koordinate hat ein Feld?**
Gezählt wird ab 0 von links oben. Einfacher: Gib dem Feld in der Karte einen Buchstaben und unter `felder` einen Namen, siehe [Karten](Karten).

**Ein Text ist zu lang**
Ein Fenster fasst 420 Zeichen. Verteile ihn auf mehrere `ausgabe`.

**Die Probe misslingt immer**
Kampftalente wie Schwerter würfelt das Spiel nicht, siehe [Grenzen](Grenzen). Sonst zeigt das Protokoll in VS Code jeden Wurf.

## Beim Spielen

**Kann ich meine Helden aus der Schicksalsklinge benutzen?**
Ja, beim Start „Helden übernehmen“ wählen. Nach dem Abenteuer kommen sie mit ihrer neuen Erfahrung zurück, auch in einen Spielstand des Originals. Siehe [Helden mitbringen](Figuren-und-Dinge#helden-mitbringen).

**„Helden übernehmen“ fehlt oder zeigt meinen Spielstand nicht**
Gesucht wird im Ordner für Spielstände und im Spielordner. Im Browser sind es die Spielstände, die beim Wählen des Spielordners dabei waren oder dort gespeichert wurden. Der mitgelieferte Stand START zählt nicht.

**Das Spiel fragt am Ende nicht nach meinem alten Spielstand**
Dort müssen dieselben Helden stehen, und keiner darf mehr Erfahrung haben als jetzt.

## Im Browser

**Mein Stand ist weg**
Der Browser merkt sich den Stand jedes bearbeiteten Abenteuers, aber nur, solange seine Daten nicht gelöscht werden. Darum regelmäßig „ZIP herunterladen“.

**Die Seite will meinen Spielordner**
Sie braucht die Dateien deines Spiels, um es zu zeigen. Sie bleiben in deinem Browser und werden nicht hochgeladen.

## Hilfe holen, Fehler melden

- **Frage oder Idee:** in den [Diskussionen](https://github.com/Ralf1108/Schicksalsschmiede/discussions). Dort kannst du auch dein Abenteuer vorstellen.
- **Fehler im Spiel, in der Prüfung oder im Editor:** als [Issue](https://github.com/Ralf1108/Schicksalsschmiede/issues). Hilfreich sind die Meldung der Prüfung, die Stelle im Skript und, wenn möglich, dein Abenteuer als ZIP.

Für beides brauchst du ein kostenloses Konto bei GitHub.
