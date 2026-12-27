# 07 · Genreübergreifende Beispiele

[Wiki](README.md) · [Workflow](08-WORKFLOW.md)

Diese generischen Beispiele sind nicht aus einem konkreten Spiel kopiert und keine exakten Regeln/Balance-Vorgaben.

| Genre | Trigger/Bedingung/Effekt | Präsentation/Input | Tests |
| --- | --- | --- | --- |
| Action-RPG | Cast/Hit -> Schaden + Burn -> periodisch | Telegrapher, Hit-VFX, Anim-Tag, Echtzeit | Kosten, Cooldown, Collision, Lag, Reconnect |
| Tactics | Zugaktion -> Reichweite/Pfad -> Status/Schaden | Raster, Deckung, AP, sichtbare Initiative | Zugnummer, deterministisches Ergebnis, Seed-Fairness |
| TCG | Kreatur entfernt -> eigene Zone? -> Karte ziehen | Kartenhand, Stack/Priorität, private Sicht | Zugriff auf Zonen, Decklimit, event chain, keine Doppelziehung |
| Tower Defense | Welle -> Spawn-Regel -> Zielauswahl -> Treffer | Reichweitenvisual, Fortschritt, Effekte | erreichbare Wege, letzte Welle, Kosten, Wellen-Skalierung |
| Racing | Oberflächenkontakt -> Grip-/Sprintregel -> Zustand | artspezifische Bewegung, Trail/Staub, Kamera | Kollision, Weg, Checkpoint, Reconciliation, Gait |
| Adventure | Interaktion -> Voraussetzungen -> Flag/Inventar/Dialogue | Point & Click, Zielhinweis, UI/SFX | Save/Load, Quest-Zyklen, Lokalisierung, Softlock |
| Simulation | Zeit/Aktion -> Ressourcen/Stimmung -> Output | Tooltips, Zeit, Emotion, klare Änderung | deterministische Ticklogik, Grenzen, Offline-Persistenz |

### Beispiel: allgemeine Statwirkung
Ein passiver Effekt hat flat +5 und Prozent +1%; es ist ausdrücklich festzulegen, ob Prozent auf Basis oder addierten Wert wirkt. Kein Standardwert wird erzwungen. Bei 100 Basis und (base+flat)*1.01 ergeben sich 106,05 vor Rundung. Prüfe auch aktuelle Ressource bei Maximalwertwechsel.

### Beispiel: neue Animation
Skill fordert anim.magic.fire je Release. Humanoid bindet Hand-Cast, Quadruped bindet Maul/Feuerstoß (nur passend zu Design). status.burn am Ziel benötigt optional eigene Körperreaktion und vfx.fire.burn. Fehlende Pflichtzuordnung muss vor Publish aufgelöst sein. Schwert-Tag allein darf Tier nicht automatisch ausrüsten.

### Beispiel: kleine prozedurale Karte
Pool: biome.forest; Dekor env.tree, env.rock. Setze Start-/Zielanker, Platzierung mit Abstand und Kollision, prüfe Erreichbarkeit; seed/version/hash sichern. Variation visuell, wettkampfrelevante Unterschiede bewusst validieren. Keine nachgebaute geschützte Karte.

[Gameplay](../skills/mgd-gamedev/references/gameplay-systems.md) · [Worlds](../skills/mgd-gamedev/references/worlds-ai.md) · [Animation](../skills/mgd-gamedev/references/animation-feedback.md).