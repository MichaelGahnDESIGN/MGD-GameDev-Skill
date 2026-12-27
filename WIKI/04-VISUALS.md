# 04 · Grafik, Animation, Sound und Game Feel

[Wiki](README.md) · [Welten und Online](05-WORLDS-ONLINE.md)

## Die Qualitätskette
| Phase | Ergebnis/Nachweis |
| --- | --- |
| Style Bible / Blockout | klare Silhouette, Komposition, Kamera, konsistente Farbpalette |
| Modeling / UV | passende Topologie, Maße, Pivots, UVs und Kollision |
| Texture / PBR | Base Color, Normal Map, Roughness, Metallic, AO, Emissive; korrekte Farbräume |
| Materials / shader | wiederverwendbare Parameter, Wind/Noise/Wasser/Fx; Export kompatibel |
| Animation / rig | natürliche Bewegung, Kontakt, Bones, IK, Retarget, Socket-Bindings |
| Light / atmosphere | gerichtetes Licht, Soft Shadows, Fog, HDRI/Reflections, ggf. Light Cookies |
| FX / audio | Treffer, Partikel, Emission/Bloom, verständliche akustische/visuelle Rückmeldung |
| Postprocessing / tiers | konsistente Colorgrade, Tonemapping, Schatten-/LOD-/Renderstufen |
| Profiling / export | echte Zielgeräte, Browser, Frametimes, Ladepfad, Budget |

Normal Maps simulieren Oberflächen; sie verändern keine Silhouette. PBR-Roughness steuert Verteilung der Spiegelung. AO soll nicht doppelt gebacken/abgedunkelt werden. Planar Reflections, volumetrischer Nebel, Cloth, SSS und aufwendige Gesichtssimulation nur falls Profiling und Renderer die Kosten rechtfertigen. HDRI als Lichtquelle ist nicht HDR-Display. Godot Web Compatibility als Baseline verifizieren, native Features mit geeigneten Alternativen annähern. Detailreferenz [Visual Production](../skills/mgd-gamedev/references/visual-production.md).

## Modulare Charakterproduktion

Sechs saubere Referenzansichten, separate Körper/Haar/Fell/Kleidungs-/Rüstungsteile, kompatible Rig-Archetypen und lokale Blender-Automatisierung. [Praxis-Wiki: Charakterpipeline](10-CHARACTER-PIPELINE.md) bietet konkrete Verfahren und Abnahme.

## Animation statt pro Skill alles neu
Ein semantischer Tag beschreibt die Rolle. Charakter-, Rig- und Skin-Bindings wählen passende Clips. Allgemeine humanoide Rigs wiederverwenden, Tiere benötigen geeignete Gaits, Körper-/Kopf-/Schweifbewegung. IK/Fußkontakt prüfen. Separate Attacks, Status-VFX, Emotionen, audio und Sockets; gemeinsam nutzbare Standardclips plus individuell gestaltete Signature-Moves. Trefferzeitpunkt bleibt in der Regel-Engine. Vorschau je kompatibler Figur und realer Kamera. Verringerte Bewegung/Animation ist erlaubte Darstellungsoption, nicht geringere Chancen.

## Standard-Animationskatalog

[Technische Checkliste](../skills/mgd-gamedev/references/character-animation-catalog.md) mit Grundbewegung (Idle, Walk, Run, Start/Stop, Turn, Jump/Land), Standard-/Spezial-/Ultimate, Zauber/Heilung, Block/Ausweichen/Item, Treffer/Besiegt/Revive, Status-/Emotions-Layern, Start/Intro/Sieg/Niederlage. Nicht jede Rolle ist ein individueller Clip; zuerst nur tatsächliche Pflichtrollen je Rig/Genre abdecken, beispielsweise kleines Startpaket von ca. 10–14 Clip-Quellen pro Archetyp als grobe Arbeitsannahme. Bindings, Sockets, Phasen, Root Policy, Fallbacks, Treffer-Lesbarkeit und reale Zielkamera/Geräte prüfen.

## Game Feel und Audio
Anticipation, sichtbare Ausführung, Trefferreaktion, Recovery; dezente Kameraimpulse/audiovisuelle Effekte, kein Verbergen von Telegraphern. Schritte nach Oberflächen, Wetter, Musikstimmung, SFX/Voice, Lautstärkebusse, klare UI-Töne. Statische Animation ist oft weniger glaubwürdig als kleine Variation; Variation darf aber Spielregeln nicht verändern. Originale, lokale oder nachweislich lizenzierte kostenlose Musik/Assets; keine kopierten Originalwerke. [Animation, Audio und Feedback](../skills/mgd-gamedev/references/animation-feedback.md).

## Beispiel einer Qualitätsprüfung
Gleiche Szene, Auflösung und Kamera, Ausgangs-/neuer Build. CPU/GPU-Frametimes, sichtbare Artefakte, Draw Calls, Speicher, kalter Start und mehrere laufende Charaktere testen. Danach nur gemessene Bottlenecks optimieren; hochwertige Materialien nicht blind reduzieren. [QA](06-QUALITY.md).