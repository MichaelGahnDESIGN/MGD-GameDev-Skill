# 06 · Qualitätssicherung, Balancing, Performance

[Wiki](README.md) · [Beispiele](07-EXAMPLES.md)

## Prüfmatrix
| Test | Beispiel |
| --- | --- |
| Unit | +5/+1% Stat, Rundung, Cooldown, Tag-Resolver |
| Property | Viele Seeds: Pfade erreichbar, Spawn-Sicherheit, keine negativen Ressourcen |
| Integration | Save-Migration, Rechte, API, Matchticket, doppelte Belohnung |
| Replay | Gleiche Eingaben/Version/Seed -> erwarteter State Hash, sofern deterministische Regeln |
| Rendering | Animationsmatrix, Trefferfenster, Shader/Fallback, Kamera/LOD |
| Echtspiel | Kernschleife, Zielgeräte, Steuerung, Frust, Klarheit, Reconnect |
| Sicherheit | Rechte direkt auf API, manipulierte Commands, OTP/Session, unberechtigte Testaktionen |
| Release | Buildversion, Changelog, Paket, Restore-/Rollback-Weg, keine ungeprüfte Live-Aktion |

Balancing: kleine aufgezeichnete Batch-Tests mit Botprofil und Version, Winrate je Charakter/Karte/Build/Map, Stichprobe, Dauer-/Statusverteilung, Ausreißer. Vergleiche nicht Äpfel/Birnen (anderer Seed, Bot, anderen Modus). Nutze human Playtests und Vorlagen; keine automatisch veröffentlichten Buffs/Nerfs. Debugmodus isolieren, keine echten Rewards oder Ränge; Logs/Backups privat.

## Profiling
30 fps ~33,3 ms, 60 fps ~16,7 ms; Ziel wählen, nicht versprechen. CPU/GPU getrennt, Frame-Time-Perzentile, Draw Calls, Dreiecke, Speicher, Stall, Startup und Netz-Latenz. Nach vorher/nachher Vergleich gezielt optimieren (transparente Partikel, Shader, LOD, Instancing, Culling, Kompression oder I/O). Check Browser-Export und Geräte, bei nicht verfügbarem Zielgerät ausdrücklich offen lassen.

## Inklusiver Input
Neubelegung, Tastatur/Controller/Touch nach Ziel, lesbare Icons unabhängig von Farbe, Kontrast, skalierbare UI, visuelle Hinweise zu Sound, reduced motion und separate Lautstärke. Internationalisierung früh, lokalisiert Textschlüssel und Platzhalter, Textausdehnung testen. Keine behauptete Compliance ohne Nachweis.

## Evidenz
Eine kurze QA-Zeile: Version/Commit, Geräteprofil, Tests, Ergebnis, Artefakt-Locator, Risiken. MGD AI PlayTest für echtes Spielerlebnis, MGD BugReport für Fehler, MGD DEV für Releaseprüfung. /todo und /wissen nach Projektregeln; Graphify bei Einrichtung aktualisieren. [Referenz](../skills/mgd-gamedev/references/quality-verification.md).