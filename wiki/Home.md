# Fernbus-Ticker Wiki

Live-Verspätungen über 30 Minuten und Ausfälle von Fernbussen an den großen ZOBs in Deutschland, Österreich und der Schweiz, dazu FlixTrain-Lagen im FlixBus.Ticker auf Telegram.

> Inoffizielles Community-Projekt, keine Verbindung zu FlixBus oder anderen Anbietern. Maßgeblich sind immer die Angaben des jeweiligen Anbieters.

## So funktioniert es
- Geprüft werden die großen ZOBs in 🇩🇪/🇦🇹/🇨🇭; gepostet werden nur Verspätungen über 30 Minuten und Ausfälle, keine Leerposts.
- Alle gesehenen Linien werden in einer Linien-Tabelle gepflegt (Linie, Start, Ziel, Zwischenstationen, erstmals/zuletzt gesehen), damit keine Linie doppelt angelegt wird.
- Entwarnungen erscheinen nur regional passend, Korrekturen per `/korrektur` an [@Uffbasse_bot](https://t.me/Uffbasse_bot).
- Ein RSS-Backup (Google Apps Script, 10-Minuten-Takt) sammelt Verkehrsmeldungen dedupliziert als Rückfallebene.

- 📄 Aktueller Status: [STATUS.md](../STATUS.md)
- 🚆 Schwesterprojekt: [publictransport](https://github.com/bo61462-cmd/publictransport)
- 📷 Blitzer & Verkehr: [Uffbasse](https://github.com/bo61462-cmd/uffbasse)
