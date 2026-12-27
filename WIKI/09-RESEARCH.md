# 09 · Studio-Techniken und Research

[Wiki](README.md)

Die ausführliche [Quellentabelle mit kostenloser praktischer Adaption](../skills/mgd-gamedev/references/studio-research.md) ist die kanonische Research-Referenz (geprüft 27.12.2026). Kein Studio-Code, keine fremden Spiellevel, keine geschützten Assets oder proprietären Designs werden übernommen.

| Methode | Was wir daraus umsetzen können |
| --- | --- |
| Epic: Tags, Abilities, Attribute/Effect/Cue | kleine typisierte, datengetriebene Engine unabhängig vom Renderer |
| Guerrilla: art-directed prozedurale Platzierung | Seed-based Assetpools, Preview, Regeln und manuelle Overrides |
| Ubisoft: prozedurale Biome/Terrain | modulare Kits, Spline und Generatoren mit Blender/Engine |
| Riot: deterministische Replays | input/event replay, State Hash, kleine reproduzierbare Tests |
| EA SEED: automatisierte Tests/Bots | lokale scripted Bots, Coverage, Batch-Balancing statt teurer ML-Trainings |
| Epic/Godot: Profiling/Scalability | feste Szenenvergleiche, Frame-Time-Budgets, Qualitätspresets, LOD |
| Accessibility Guidelines | konkrete Eingabe-/Darstellungsprüfungen, kein automatisches Compliance-Versprechen |

Praktisches Vorgehen: aus jeder Quelle ein überprüfbares Problem und eine kleine Maßnahme formulieren; mit vorhandenen Tools umsetzen, Profiling/Playtest als Beleg, keine überdimensionierte Studio-Infrastruktur nachbauen. Quellen werden bei neuen Versionen gezielt nach Bedarf überprüft. Öffentliche technische Ideen sind keine Lizenz zur Übernahme des Quellcodes oder der Assets.

### Selektive Studio-Methoden
[Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) (MIT) liefert Anregungen zu risikobasiertem Prüfaufwand, Vertical Slice, Balancing, Profiling, Regression und kurzen Checkpoints. [Eigene MGD-Adaption](../skills/mgd-gamedev/references/studio-research.md#selective-studio-workflow); kein zweites Framework, keine automatische Installation oder Agenten-/Hook-Pflicht. Fehlende Messdaten als nicht geprüft ausweisen.
