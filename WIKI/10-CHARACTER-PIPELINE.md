# 10 · Modulare 3D-Charaktere, Hair/Fur, Kleidung und Animation

[Wiki](README.md) · [Visuals](04-VISUALS.md) · [QA](06-QUALITY.md) · [Technische Referenz](../skills/mgd-gamedev/references/modular-character-production.md)

## Warum modular?

Eine schöne Charakterillustration ist noch kein gutes Spielmodell. Ein Image-to-3D-Ergebnis kann Haare und Kleidung verschmelzen, Topologie unbrauchbar für Gelenke machen oder Rückseiten erfinden. Statt den kompletten Charakter immer wieder generieren zu lassen, erst Identität freigeben, eine brauchbare Basis bauen oder reparieren und anschließend gezielt hochwertige, separate Module erstellen. So können Modelle, Materialien, Skelett, Animationen und Skins über mehrere Spiele wiederverwendet werden, sofern die Art Direction und Kompatibilität stimmen.

## Von der Idee bis zum Spiel

| Phase | Ergebnis |
| --- | --- |
| Konzept | Freigegebener eigener Stil, Silhouette, Rolle, Farbpalette, Outfit und Proportion |
| Referenz | Sechs saubere, separate Ansichten mit gleicher neutraler Pose: Front, links, rechts, Rücken, oben, unten; ggf. separates Sohlen-/Detailblatt |
| Basis | Deformationsfähiges Modell, saubere UVs, geeignete Gelenktopologie und Maßstab |
| Module | Kopf, Haare, Fell, Kleidung, Umhang, Ausrüstung, Materialvarianten |
| Rig | Archetyp, Bones, Gewichte, Sockets, geprüfte Rest Pose |
| Look | PBR oder Toon/Cel-Material mit kontrollierten Lichtbändern, Rim und optionalen Outlines |
| Bewegung | Locomotion, Aktionen, Reaktionen, sekundäre Bewegungen, Emotionen |
| Export | Master .blend, Runtime-GLB/glTF oder passender Engineadapter, Registry/Manifest |
| Prüfung | Import, Deformation, Kombinationsmatrix, Gameplay-Kamera, Geräteperformance, Lizenzen |

Tripo ist ein optionaler bereits autorisierter Weg, kein Pflichttool. Laut aktueller Dokumentation verarbeitet Multi-View bis zu vier Ansichten; die obere und untere Ansicht bleiben zusätzliche Blender-Referenzen. Keine Projektkosten, keine separate API, keine unkontrollierten Credits. Details inklusive Kamerakonvention, Pose, Beleuchtung und Qualitätscheck im [3D-Artist-Produktionsleitfaden](https://github.com/MichaelGahnDESIGN/MGD_3D-Artist_Skill/blob/HEAD/skills/mgd-3d-artist/references/MGD_Modular-Character-Pipeline.md), sofern verfügbar.

**Animationsplanung:** [Standardkatalog und minimale Clip-Produktion](../skills/mgd-gamedev/references/character-animation-catalog.md) vor Serienproduktion nutzen. Rollen, Pose/Clip, Animationstag, Rig und Skillphase getrennt halten; zusätzliche Clips nur bei tatsächlich erforderlicher Mechanik.

## Was auf mobilen Geräten sinnvoll ist

| Element | Baseline | Optional bei gemessenem Nutzen |
| --- | --- | --- |
| Haare | Opaque Mesh-Haarsträhnen, UV-Highlights | wenige Cutout-Cards, weitere sekundäre Bones |
| Fell | Modellierte Fellbüschel, Textur/Normal Maps, Gewichte | ausgewählte Fur Cards; Shell-Fur nur nach Overdraw-Test |
| Umhänge | wenige gewichtete Bone-Ketten, vorbereitete Bewegung | begrenzte Runtime-Dynamik oder offline gebackene Animation |
| Gesicht | wenige Morphs/Bones | differenzierte Gesichtsanimation |
| Materialien | einheitliche Shader-Parameter, stilisierte Lichtbänder | gerätefähige Outline-/Rim-/Detail-Effekte |

Detaillierte Schatten/Fell sind nicht automatisch bessere Grafik. Erst tatsächliche Kamera und mehrere bewegte Einheiten testen. Ein kosmetischer Skin darf keine Reichweite, Hitbox, Geschwindigkeit, Sichtbarkeit wichtiger Signale oder Timing verändern.

## Wiederverwendbare Blender-Werkzeuge

Die folgenden Builder sind **geplant als allgemeine Werkzeuge**, nicht als mitgelieferte Software: ReferencePack, HairBuilder, FurBuilder, GarmentBuilder, CapeBuilder, RigBuilder, MaterialBuilder, AnimationManager, LODGenerator und Exporter/Validator. Jeder arbeitet möglichst lokal, mit stabilen IDs, Konfiguration, Seed, nachvollziehbarer Ausgabe, Dry-run und einem kleinen QA-Bericht. Erst einen Charakter und eine Animation prüfen, dann skalieren. Vermeide zusätzliche Engine-Plugins ohne nachgewiesenen Nutzen.

## Beispiel: stilisierter Jäger und pelzige Kreatur

Zwei originelle Figuren teilen sich den Materialstil und die gleichen semantischen Skill-Tags, benötigen aber unterschiedliche Rig-Archetypen. Der Jäger bekommt separate Haarclumps, einen kurz geriggten Mantel und einen Waffensocket. Die Kreatur bekommt Fellbüschel mit übertragenen Gewichten, eine Schweifkette, geeignete Laufanimationen und separate Klauenangriffsrollen. Die Wirkung des Skills bleibt identisch, wenn seine Regeln dieselben sind; Animation und VFX dürfen je Figur variieren. Über den Skin-Kompatibilitätscheck verhindern wir fehlerhafte Ausrüstung und fehlende Posen.

## Abnahme vor Serienproduktion

- [ ] Sechs Referenzansichten stimmen in Identität/Proportionen/Asymmetrie überein; Sichtbarkeit altersgerecht.
- [ ] Masterdateien, Herkunft, Lizenz, Export, Asset-ID und Version erfasst.
- [ ] Rig-Socket-Zuordnung, Gewichtung, Kontakthaltung und Bewegungen auf allen Pflichtclips geprüft.
- [ ] Hair/Fur/Cloth-Module bei Extremposen und LOD-Wechseln lesbar und ohne störende Artefakte.
- [ ] Native und Web-/Mobile-Renderer, Zielauflösung, mehrere Akteure, Ladezeit, Frametimes, Draw Calls, Speicher und Transparenz geprüft.
- [ ] Skin-Varianten und erforderliche Skill-/Animationstags geprüft; keine visuellen PvP-Vorteile.
- [ ] Dokumentation und tatsächliche Testresultate im Projekt aktualisiert; keine erfundenen Test- oder Kostenangaben.

[Technische Referenz](../skills/mgd-gamedev/references/modular-character-production.md) ist die GameDev-Grundlage; detaillierte DCC-Implementierung liegt im spezialisierten [MGD 3D Artist Skill](https://github.com/MichaelGahnDESIGN/MGD_3D-Artist_Skill). Keine Pflicht, das gesamte Wiki in KI-Kontext zu laden. Keine getestete Engine-Integration oder fertige Werkzeuge in dieser Dokumentationsversion.
