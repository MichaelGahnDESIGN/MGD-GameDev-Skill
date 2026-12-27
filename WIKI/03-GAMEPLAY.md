# 03 · Gameplay, Tag-System und visueller Effekt-Builder

[Wiki](README.md) · [Visuals](04-VISUALS.md)

## Beispiel: Fähigkeiten und Karten mit derselben Idee
Ein Feuerzauber löst beim Treffer Schaden und eine Verbrennung aus. Eine Karte löst bei einem Ereignis eine Ziehoperation aus. Beide nutzen Trigger, Bedingung, Ziel, typisierten Handler und Ergebnis. Die Regeln unterscheiden sich (Sekunden/Ticks vs Zug/Phase/Priorität). Es gibt keine automatische Gleichsetzung dieser Zeiteinheiten.

**Skill-Datensatz:** Name/Übersetzungs-ID, Icon/Beschreibung, einfache Suchlabels, Typ, kompatible Figuren, Unlock, Slots, Kosten, Trigger, Ziel, Effektkarten, Dauer/Cooldown/Stack, technische Präsentationstags und Version. Eigene Handler nur, wenn vorhandene Bausteine nicht reichen. Keine frei ausführbare Formel oder Script.

| Feld im Builder | Beispiel (fiktiv) |
| --- | --- |
| Effekt | Schaden |
| Quelle/Ziel | Caster / Gegner |
| Formel | caster.satk × 0,07 |
| Folgeeffekt | Verbrennen |
| Dauer/Tick | Modus explizit |
| Suchlabels | Flame, Burn |
| Technische Referenzen | status.burn, anim.magic.fire |
| Test | Rohschaden, Mitigation separat, Timing, Stack/Refresh |

[Illustrativer JSON-Skill](../skills/mgd-gamedev/examples/effect-definition.json). Er ist kein ausführbares Spiel-Format.

## Tag-Manager
Freie Labels für Such-/Filterfacetten sind normalisiert und dürfen keine Mechanik auslösen. Technische IDs wie anim.attack.sword, status.burn, vfx.fire.burn, emotion.joy referenzieren eine geprüfte Domäne. Alias Tag-A-Sword ist eine verständliche Oberfläche. Ein Skill mit gleichzeitigem Buff und Debuff kennzeichnet Effekte je Ziel; Angst als Mimik ist nicht automatisch ein spielerischer Kontrollverlust. [Beispielregistry](../skills/mgd-gamedev/examples/tag-registry.json).

Editor erlaubt kombinierte Filter, Reference/Usage-Analyse, Batch-Zuordnung, validierte Tags, Alias-Änderung und Versionen; Treffer- und Zielregeln bleiben serverautoritativ. Jeder kompatible Charakter erhält ein passendes Präsentationsbinding (Modell, Rig, Clip, VFX/Socket, Audio). Die gleichen Mechanikdaten können mit eigenen Körperbewegungen unterschiedlicher Figuren dargestellt werden.

## Skilltree und Slots
Globaler Katalog und individuelle Bäume mit Knotenreferenzen und Voraussetzungen. Unlock, aktivierte Knoten, ausgerüstete aktive/passive Skills und kosmetische Slots getrennt. Prüfe Budget, Voraussetzungen und Zyklen. Entscheide fürs Spiel, ob Account oder Charakter levelt; keine ungewollte Machtsteigerung. In Ranked keine durch bezahlte/angesammelte Progression gekaufte Macht. Gleichwertige Buildbudgets/Pool oder Leihskills prüfen.

## QA vor Publish
Ungültige Variable, Division durch 0, Überläufe, fehlende Clips, unzulässiger Charakter, ungültige Stackregeln, Event-Zyklen, Reconnect/doppelte Ereignisse testen. Tutorial und Tooltip zeigen tatsächliche Mechanik. Testmodus isoliert; veröffentlichte Definitionen immutable. [Gameplay-Referenz](../skills/mgd-gamedev/references/gameplay-systems.md), [Animationsreferenz](../skills/mgd-gamedev/references/animation-feedback.md).