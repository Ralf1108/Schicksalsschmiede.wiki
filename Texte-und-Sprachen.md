# Texte und Sprachen

Texte dürfen direkt im Skript stehen. Besser sammelst du sie in einer eigenen Datei: Das Skript bleibt kurz, Korrekturlesen wird leichter, und Übersetzungen werden möglich.

## Texte: allgemein/texte_de.json

Ein Name je Text:

```json
{
  "ankunft": "Euer Weg führt in ein kleines Dorf. In einem Haus am Platz brennt noch Licht.",
  "spuren_gefunden": "%s kniet nieder. Klebrige Fäden, ganz frisch.",
  "ende": "Die Witwe bewirtet euch.\n\nIhr habt das Abenteuer bestanden!"
}
```

Im Skript steht dann `texte.` und der Name:

```
bei neues_spiel
  ausgabe texte.ankunft
```

- `\n` ist ein Zeilenwechsel, `%s` und `%d` füllt `format` aus: `ausgabe format(texte.spuren_gefunden, name(held))`.
- Auch in den Karten geht `"texte.name"`, etwa bei `haustür` und `gerüchte`.
- Die Maus über `texte.ankunft` zeigt den Text. **F2** benennt ihn überall um.

## Der Hinweis „Text direkt im Skript“

Die Vorlage sammelt ihre Texte in `texte_de.json`. Schreibst du einen neuen Text ins Skript, erinnert dich eine gelbe Linie daran. Das Abenteuer läuft trotzdem. So räumst du auf:

1. In `allgemein/texte_de.json` einen Eintrag anlegen: `"hufeisen": "Im Gras blinkt etwas."`. Zwischen zwei Einträgen steht ein Komma, nach dem letzten keins.
2. Im Skript den Namen benutzen: `ausgabe texte.hufeisen`

## Namen: allgemein/namen.json

Namen von Orten, Gebäuden, Personen, Gegenständen und Monstern stehen in `namen.json`. Sie werden nicht übersetzt.

```json
{
  "birkenau": "Birkenau",
  "haus_der_witwe": "Haus der Witwe"
}
```

```
ort dorf namen.birkenau, 200, 150
  gebäude namen.haus_der_witwe
```

## Übersetzen

Leg neben `texte_de.json` eine zweite Datei mit denselben Namen an, zum Beispiel `texte_en.json`:

```json
{
  "ankunft": "Your path leads to a small village. A light is still burning in a house on the square."
}
```

- Was dort fehlt, bleibt deutsch. Die Prüfung nennt fehlende Texte als Hinweis.
- Auf der Webseite erscheint dann die Auswahl „Sprache“. Im Skript wechselt `sprache "en"`.
- Das Kürzel ist frei: `en`, `fr`, `nl` …
- Die gewählte Sprache steht im Spielstand.
- Willst du keine Übersetzung, lösch `texte_en.json` der Vorlage einfach.

Übersetzt werden nur **deine** Texte. Die Menüs des Spiels bleiben deutsch.

## Was die Schrift kann

Das Spiel zeigt alles in **Großbuchstaben**. Es kennt Ä Ö Ü ß é á „ “ – ’ und die Zeichen einer einfachen Tastatur. Ein Textfenster fasst 420 Zeichen, längere Texte verteilst du auf mehrere `ausgabe`.

**Ausführlich:** [texte.md im Repo](https://github.com/Ralf1108/Schicksalsschmiede/blob/modularisierung/docs/dsa-script/texte.md)
