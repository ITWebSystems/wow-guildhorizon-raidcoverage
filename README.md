# GuildHorizon_RaidCoverage

**Raid-Planer für WoW Forever: Gruppen aus der Gilde zusammenstellen und sehen, welche Buffs, Debuffs und Hilfen fehlen.**

Zusatz-Addon zu [GuildHorizon](https://github.com/ITWebSystems/wow-guildhorizon-addon) („Your Guild. Connected.“). Eigenes Repo seit der Aufteilung des früheren Gesamt-Repos; die Historie des Ordners ist erhalten.

**Version:** 0.2.0 · Start: `/ghrc` (auch `/raidcoverage`, `/gh raid`) · **Nur mit Mock-Tests geprüft – im echten Client noch NICHT verifiziert.**

## Installation
1. Das Hauptaddon **GuildHorizon** installieren (Pflicht-Abhängigkeit, `## Dependencies: GuildHorizon`).
2. Den Ordner `GuildHorizon_RaidCoverage/` (oder die ZIP aus den Releases) neben `GuildHorizon/` nach `<WoW>/_forever_/Interface/AddOns/` legen, WoW komplett neu starten.

## Beschreibung
**GuildHorizon_RaidCoverage** ist ein Raid-Planer (Classic/WoW Forever) als eigenes, **nachladbares** Addon (Ordner `GuildHorizon_RaidCoverage/`). **Pflicht-Abhängigkeit ist GuildHorizon** (`## Dependencies: GuildHorizon`, zusätzlich eine Laufzeitprüfung): Mitglieder und Klassen kommen ausschließlich über die Schnittstelle `GuildHorizonAPI` (`Api.lua`), ohne Notizen und GUIDs; ohne Gildenaddon bleibt RaidCoverage inaktiv.
- **Installation:** Ordner `GuildHorizon_RaidCoverage/` neben `GuildHorizon/` nach `Interface/AddOns/` kopieren, Client neu starten. **Starten:** Knopf **„RaidCoverage laden/öffnen“** in der Kopfzeile des GuildHorizon-Fensters oder `/gh raid` (auch `/ghrc`, `/raidcoverage` sobald geladen). Nach dem ersten Laden lädt GuildHorizon es beim Start mit (`/gh raid autoload off` schaltet das ab).
- **Funktion (Stufe 1):** Gruppen für 5/10/20/40 Spieler (bis 8 × 5 Plätze) mit Gildenmitgliedern oder Klassen-Platzhaltern und Skillung belegen; Auswertung der **Abdeckung** von Raid-Buffs (inkl. Paladin-Segen), Gruppen-Buffs (Auren, Totems, Schlachtruf …, je Gruppe), Debuffs (inkl. Flüche) und Hilfen (Fluch/Gift/Magie entfernen, Kampfwiederbelebung …) mit Wertung, „Fehlt“-Liste und Tooltips; Zusammensetzung (Klassen, Tanks/Heiler/Schaden gegen Richtwerte). Pools (ein Paladin = ein Segen, ein Schamane = ein Totem je Element, ein Hexer = ein Fluch) werden berücksichtigt. Der Plan wird in `GuildHorizonRaidCoverageDB` gespeichert. **Gruppe einlesen (0.2.0):** Knopf in der Kopfzeile oder `/ghrc scan` übernimmt die aktuelle 5er-Gruppe bzw. den Raid (Name, Klasse, Gruppe) in den Plan und ersetzt ihn nach Rückfrage; Skillungen bleiben offen (nicht auslesbar). Folgt später: Instanz-Empfehlungen („welche Klassen passen zu Instanz X“).
- **Daten:** `Data.lua` ist eine Ausgangsbasis nach Classic-Wissen; **WoW Forever (1.60.1) ist nicht exakt Classic** und die Daten sind dafür **nicht geprüft** (vorhandene Buffs/Totems/Auren, Talente, Stapelregeln, deutsche Namen, Raidgrößen). Es gibt keine Fraktionsregeln (Paladine auch bei der Horde). Logo: `Media/logo.tga` (`make_raidcoverage_logo.py` (Tools-Repo, `raidcoverage/tools/`) aus `assets/img/raidcoverage/logo_raidcoverage.png`). Vorschau aus dem Mock: `lua5.1 ../wow-guildhorizon-tools/raidcoverage/tests/dump_rc.lua > rc.json && python3 ../wow-guildhorizon-tools/raidcoverage/tests/render_ui.py rc.json out.png`.

## Kompatibilität
| GuildHorizon_RaidCoverage | GuildHorizon (Hauptaddon) | Schnittstelle |
| --- | --- | --- |
| 0.2.0 | ab 0.25.0 | `GuildHorizonAPI` Version 1 |

**Repo-Aufbau:** Die Repo-Wurzel *ist* das Addon (`GuildHorizon_RaidCoverage.toc` liegt direkt im Wurzelverzeichnis, kein Unterordner). Zum Installieren aus dem Git-Checkout den Repo-Inhalt in einen Ordner `GuildHorizon_RaidCoverage/` unter `Interface/AddOns/` kopieren oder besser die ZIP aus den Releases nehmen (enthält den Ordner `GuildHorizon_RaidCoverage/`).

## Tests
`../wow-guildhorizon-tools/run-tests.sh raidcoverage` (Tests und Hilfsskripte liegen im Repo [wow-guildhorizon-tools](https://github.com/ITWebSystems/wow-guildhorizon-tools), nicht hier) – lädt zusätzlich das Hauptaddon aus einem Checkout von [wow-guildhorizon-addon](https://github.com/ITWebSystems/wow-guildhorizon-addon) (über den Staging-Ordner des Tools-Repos, `GH_MAIN` überschreibt). Das ersetzt keine In-Game-Tests.

## Release
Git-Tag `vX.Y.Z` löst den Workflow `.github/workflows/release.yml` aus: ZIP mit Ordner `GuildHorizon_RaidCoverage/` an der Wurzel (Repo-Wurzel = Addon, ohne README/CHANGELOG/Doku; `.pkgmeta` für andere Packer vorhanden), **Release als Entwurf** (Vorabversion).

## Lizenz
Noch nicht festgelegt.
