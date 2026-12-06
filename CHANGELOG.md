# Changelog

Format nach [Keep a Changelog](https://keepachangelog.com/de/), Versionierung nach SemVer. Die Versionen bis 0.2.x entstanden im Gesamt-Repo (damals gemeinsam mit dem Hauptaddon); Daten stammen aus dessen Änderungsprotokoll.

## [Unveröffentlicht]
### Geändert
- Test-Suche nach dem Hauptaddon nur noch in `../wow-guildhorizon-addon` (Ordner umbenannt, vorher auch `../wow-stonefield-addon`).
- Eigenes Repository `wow-guildhorizon-raidcoverage` (zuvor Ordner im Repo des Hauptaddons). Tests laden das Hauptaddon aus einem separaten Checkout (`GH_MAIN`). Release-Workflow für ZIP-Entwürfe ergänzt.

## [0.2.0] – 2026-12-06
- „Gruppe einlesen“: übernimmt die aktuelle Gruppe bzw. den Raid in den Plan (Knopf in der Kopfzeile, `/ghrc scan`).

## [0.1.2] – 2026-12-05
- Neue Warcraft-Oberfläche im Stil des Hauptaddons (Themes Allianz/Horde).

## [0.1.1] – 2026-12-01
- Bezug auf WoW Forever (1.60.1) statt Classic; keine Fraktionsannahmen mehr (Paladine auch bei der Horde); Datenbasis als nicht geprüft gekennzeichnet.

## [0.1.0] – 2026-11-30
- Erster Stand: Raid-Planer für 5/10/20/40 Spieler mit Buff-/Debuff-Abdeckung, Zusammensetzung und Anbindung über `GuildHorizonAPI`.

