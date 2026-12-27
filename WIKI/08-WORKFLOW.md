# 08 · MGD Workflow, null Zusatzkosten und Tokens sparen

[Wiki](README.md) · [Recherche](09-RESEARCH.md)

## Die Begleiter gezielt nutzen
- /dev: Plan, Implementierung, Prüfung und ggf. ausdrücklich beauftragter Release.
- /todo: tatsächliche Arbeit in bestehender Liste, keine zweifache Aufgabenquelle.
- /wissen: bestätigter Stand, Entscheidung, Nachweis, Risiko und offene Punkte; Graphify als optional/eingerichtete Strukturkarte.
- /platform: bei Plattform/Accounts/Editor, Rechte, Datenschutz, Betrieb und Ressourcen. Bestehende Builder-Regeln beachten; kein pauschaler Setup-Befehl.
- MGD 3D Artist: bei Bedarf Spezialworkflow für Assets/Rigs/Shader.
- MGD AI PlayTest/BugReport: Nutzbarkeit und reproduzierbare Spielprobleme.
- Backup, ProjectClean und Thread: nur passend bei Sicherung, Cleanup und Übergabe. Siehe [Primärlinks](../README.md#zusammenspiel-mit-mgd-skills).

## Praktischer Auftrag
1. Status und passende Projektregeln lesen, vorhandenen Graph bei Bedarf befragen.
2. Ein Referenzmodul plus konkret betroffenen Code auswählen.
3. Eine wiederverwendbare Komponente nutzen/erweitern, kleinste relevante Prüfungen durchführen.
4. Ergebnisse mit kurzen Belegen, aktualisiertem TODO/Stand und nächsten Schritten festhalten.
5. Fehlende Tools und Tests nennen, nicht fälschlich als erledigt einstufen.

## Budget
| Kostenquelle | Regel |
| --- | --- |
| Engine/Editor | vorhandene berechtigte freie Software bevorzugen; keine neue Gebühr |
| Assets | selbst erstellen, lokal reparieren/reusen, geprüfte kostenlose kommerzielle Rechte |
| KI | deterministische Skripte/Generatoren vor neuer Generierung; kein neues Guthaben/API/Subscription |
| Test | lokale, kleine headless Batch-Tests; keinen neuen Cloud-Runner oder GPU-Dienst |
| Betrieb | vorhandene autorisierte Ressourcen messen; keine VPS-/Storage-Upgrades ohne Auftrag |
| Tokens | Referenzen selektiv, stabile IDs/Cache/Manifest, keine vollständigen Logs, kleine Diffs |

Kostenfreie Software ist nicht automatisch beliebig redistributierbar; Lizenz prüfen, Credits/Notices anlegen. Kostenloses Kontingent ist keine Zusicherung. Keine globale Installation, Hooks oder automatischer Scope-Wechsel. Keine Private-/Spielerdaten, Zugangsdaten, Backups oder Rohlogs im öffentlichen Skill oder Git. Kein automatischer Release. [Production](../skills/mgd-gamedev/references/production.md) und [Free tools](../skills/mgd-gamedev/references/engines-tools.md).