# Pokerabend Gametool

*by Tobi*

Browser-Tool rund um den Pokerabend: Equity trainieren, gegen Bots üben und den Vor-Ort-Abend organisieren. Läuft komplett im Browser über GitHub Pages: ohne eigenen Server, ohne Installation, ohne Account. Auf dem Handy lässt es sich als App zum Startbildschirm hinzufügen.

**[👉 Tool öffnen](https://tweilandlpz.github.io/pokerabend-tool/)**

## Modi

- **Live-Equity-Modus**: Starthand und Board wählen (manuell oder per Kamera-Scan) und die Gewinnwahrscheinlichkeit per Monte-Carlo-Simulation gegen 1–8 Gegner berechnen. Dazu gibt es Positions-Heuristik, Pot Odds und Tipps zur Starthand.
- **Bot-Game**: Texas Hold'em gegen 1–5 Bots (einfach oder schwer), mit Side-Pots, Showdown und Equity-Anzeige.
- **Live Event Planung**: Blind-Timer mit editierbarem Zeitplan und Vollbild, Spielerliste mit Buy-ins und Platzierungen, Payout-Rechner und Export als Text (z. B. für WhatsApp). Die Daten werden lokal im Browser gespeichert.
- **Scoreboard**: Pokerabend-Siege inklusive der früheren Online-Runden, gelesen aus `scoreboard.json`.

## Scoreboard pflegen

1. Im Tool auf der Startseite unter „Vor-Ort-Pokerabend eintragen“ den Sieg erfassen. Er wird zunächst nur auf diesem Gerät gespeichert.
2. „scoreboard.json herunterladen“ klicken.
3. Hier im Repo **Add file → Upload files**, die Datei hochladen (sie überschreibt die alte) und committen.
4. Nach etwa einer Minute ist der Eintrag für alle sichtbar. Die lokale Kopie wird automatisch entfernt.

Einträge korrigieren oder löschen: `scoreboard.json` direkt auf GitHub bearbeiten.

**Hinweis:** `scoreboard.json` ist öffentlich lesbar. Bitte nur Vornamen oder Spitznamen eintragen.

## Online-Modus (archiviert)

Bis Dezember 2026 gab es einen Online-Mehrspielermodus mit eigenem WebSocket-Server. Der Server wurde abgeschaltet. Den letzten Stand mit Online-Modus findest du im Branch `online-modus-v1`.

## Update

Neue Version veröffentlichen: `index.html` im Repo durch die aktualisierte Datei ersetzen (Upload mit gleichem Dateinamen, dann Commit). Der Link bleibt gleich.

## Technik

Eine einzige HTML-Datei, kein Framework, kein Build-Schritt. Handbewertung, Simulation und Bot-Logik laufen client-seitig in JavaScript. Spieldaten verlassen den Browser nicht. Externe Abrufe gibt es nur für Schriftarten (Google Fonts) und, ausschließlich beim Kamera-Scan, für die Texterkennungs-Bibliothek Tesseract.js (jsDelivr).
