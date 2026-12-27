<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD_DEV_SKILL/main/assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>
<p align="center"><img src="assets/banner.svg" alt="MGD GameDev Skill" width="100%"></p>
<p align="center">
  <img alt="Lizenz: MIT" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD-GameDev-Skill?label=Lizenz">
  <img alt="Status: Pre-Alpha" src="https://img.shields.io/badge/Status-Pre--Alpha-orange">
  <img alt="Godot first" src="https://img.shields.io/badge/Godot-first-478CBF">
  <img alt="Engineunabhängig" src="https://img.shields.io/badge/Engine-neutral-555">
  <img alt="Kosten: 0 Zusatzkosten" src="https://img.shields.io/badge/Zusatzkosten-0%20%E2%82%AC-brightgreen">
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# MGD GameDev Skill

**Ein modularer, engineunabhängiger Wissens- und Workflow-Skill für KI-gestützte Spieleentwicklung. Godot-first, aber nicht Godot-only.**

[Wiki](WIKI/README.md) · [Skill-Datei](skills/mgd-gamedev/SKILL.md) · [Installation](WIKI/01-START.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Lizenz](LICENSE)

## Warum ich den Skill gebaut habe

Gute Spiele entstehen nicht dadurch, dass eine KI möglichst viele Dateien oder Assets generiert. Sie entstehen aus einer überzeugenden Spielidee, klaren Regeln, wiederverwendbaren Systemen, hochwertigen Animationen und Effekten, messbarer Performance und sehr vielen sinnvollen Iterationen.

Der MGD GameDev Skill sammelt diese Arbeitsweise in einem portablen Paket für ChatGPT/Codex, Claude Code und kompatible Agenten. Statt für jedes neue Spiel wieder bei null anzufangen, können Spielentwickler und KI-Agenten dieselben Prinzipien für Skilltrees, Kartenfähigkeiten, Tags, Charaktere, Effekte, Welten, Grafik, Multiplayer und Content-Editoren wiederverwenden.

**Null zusätzliche Kosten sind eine Grundregel.** Vorhandene freie Software, lokale Automatisierung, eigene und lizenzgeprüfte Assets sowie vorhandene berechtigte Serverkapazität gehen vor externen Diensten. Das bedeutet nicht, dass Hardware, Strom, Hosting oder jedes freie Kontingent kostenlos sind. Der Skill empfiehlt keine neuen kostenpflichtigen Abonnements, Credits, Stockpakete, Renderdienste oder Engine-Lizenzen.

## Inhaltsverzeichnis

- [Funktionen und Umfang](#funktionen-und-umfang)
- [Architektur und Effekt-Builder](#architektur-und-effekt-builder)
- [Tags und Animationssystem](#tags-und-animationssystem)
- [Grafik und Game Feel](#grafik-und-game-feel)
- [Modulare Charakterproduktion](#modulare-charakterproduktion)
- [Engines und Genres](#engines-und-genres)
- [Studio-Methoden und Qualität](#studio-methoden-und-qualität)
- [Zusammenspiel mit MGD-Skills](#zusammenspiel-mit-mgd-skills)
- [Token-Effizienz](#token-effizienz)
- [Installation und Nutzung](#installation-und-nutzung)
- [Repository und Wiki](#repository-und-wiki)
- [Status, Sicherheit und Support](#status-sicherheit-und-support)

## Funktionen und Umfang

| Wissensbereich | Was der Skill abdeckt |
| --- | --- |
| Game Design & Produktion | Core Loop, USP, Spielspaß, Zielgeräte, 2D/2.5D/3D, Vertical Slice, Art Bible, Playbook |
| Datengetriebene Systeme | Versionierte Definitionsdaten, Trigger, Bedingungen, Variablen, Formeln, Ereignisse und typisierte Effekt-Handler |
| Tag-System | Freie Such-Tags, technische Tags, Alias/Hierarchie, Filter, Referenzprüfung, automatische Asset-/Animationszuordnung |
| Skills, Karten und Items | Charakterattribute, Skilltrees, Slots, Unlocks, aktive/passive Effekte, Buff/Debuff, Status, Cooldowns, Stack-Regeln, Karten-Zonen |
| Charaktere und Animationen | Rigs, Bones, IK, Retarget, modulare Modelle, Emotions-/Gesichtstags, Phasen, VFX/SFX-Sockets und Bindings |
| Grafik und Technische Kunst | Normal Maps, PBR, Texturen, Shader, Licht, Schatten, Reflection, Bloom, Fog, Partikel, prozedurale Assets, Qualitätsprofile |
| Weltgenerierung & NPCs | Seed, Biome, modulare Regeln, Spline, Spawn- und Pfadvalidierung, Bots, Verhalten, Gegner |
| Plattform & Multiplayer | Serverautorität, Headless, REST/WSS, Match-Ticket, Reconnect, Accounts, Freunde, Rating, Moderation, Editor |
| Fairness & Wirtschaft | Kosmetika, Inventar/Währung, sichere Belohnungen, kein erkaufter Wettbewerbsvorteil als Designempfehlung |
| Qualität & Betrieb | Unit/Integration/E2E, Balancing-Bots, Replays, Browser- und Geräteabnahme, Barrierefreiheit, Lokalisierung, Profiling, Releases |

Alle Themen sind Empfehlungen für die gezielte Planung und Entwicklung, keine Verpflichtung für jedes Projekt. Offline-Singleplayer braucht keine zentrale Account-Plattform, ein kleines TCG braucht keine 3D-Pipeline. Bestehende Regeln und Technologien werden nicht blind ersetzt.

## Architektur und Effekt-Builder

```mermaid
flowchart TD
    A["Content-Editor: Name, Icon, Tags, Werte"] --> B["Versionierte Definitionen"]
    B --> C["Schema und Regelvalidierung"]
    C --> D["Freischaltung und Loadout"]
    D --> E["Autoritative Regel-Simulation"]
    E --> F["Ereignisse und typisierte Effekte"]
    F --> G["Animation, VFX, Audio, UI"]
    F --> H["Spielzustand / Persistenz"]
    C --> I["Sandbox / Balancing-Tests"]
```

Der wichtigste Grundgedanke: **Eine Mechanik wird genau einmal implementiert und anschließend aus wiederverwendbaren Bausteinen zusammengesetzt.**

Ein Zauber, eine TCG-Karte, ein Trank oder eine Falle kann denselben strukturellen Vertrag haben:

| Baustein | Beispiel |
| --- | --- |
| Trigger | Bei Treffer, bei Zugbeginn, beim Ziehen, bei Eintritt in Zone |
| Bedingung | Ziel besitzt Status Burn; Ressource verfügbar |
| Ziel | Caster, Gegner, Team, Karte, Fläche |
| Effekt | Schaden, Heilung, Stat-Modifikator, Karte ziehen, Status, Spawn |
| Werte | Typisierte Variablen wie caster.satk oder target.hp |
| Zeit | Dauer, Intervall, Cooldown, Ladung, Runde/Tick |
| Darstellung | Animations-, VFX-, Audio- und Emotionstags |

Ein visueller Effekt-Builder kann Name, Beschreibung, Icon, Tags, Freischaltung, Effekte und Testwerte konfigurieren. Der serverseitige Interpreter nutzt registrierte Handler und begrenzte Ausdrücke statt beliebigem eval. Der Editor veröffentlicht nur geprüfte Content-Versionen. Ein aktives Match behält seine Regeln. [Detailreferenz](skills/mgd-gamedev/references/gameplay-systems.md) · [Wiki: Effekt-Builder](WIKI/03-GAMEPLAY.md).

## Tags und Animationssystem

[Standard-Animationskatalog](skills/mgd-gamedev/references/character-animation-catalog.md): vollständige Rollen-Checkliste für Bewegung, Angriffe, Zauber, Status, Emotionen, Spawn, Sieg und Niederlage; rigbasierte Wiederverwendung, klare Bindings und kleine Startpakete statt neuer Clips für jeden Skill. [Wiki: Animationen](WIKI/04-VISUALS.md).


Tags beschreiben **was** gebraucht wird. Die Präsentation entscheidet, **wie** es aussieht. Beispiele:

| UI-Label / Tag | Technische ID | Bedeutung |
| --- | --- | --- |
| Tag-A-Sword | anim.attack.sword | Schwertangriff |
| Tag-D-Shield | anim.defense.shield | Schildverteidigung |
| Tag-E-Burn | anim.effect.burn | brennende Zielreaktion |
| Joy / Fear | emotion.joy / emotion.fear | Emotion |
| Flame / Shock | freie Such-Tags | Such-/Filterkennzeichnung |
| Buff / Debuff | effect.buff / effect.debuff | explizite Polarität je Effekt |

Gemeinsamer Katalog, typisierte Tags getrennt von frei benennbaren Such-Labels. Charakter-/Rig-/Skill-/Skin-spezifische Zuordnungen, überprüfte Varianten und Fallbacks, VFX/SFX-Sockets, Animationstiming und Kompatibilitätsmatrix. Ein humanoider Charakter und ein Tier können dieselbe Fähigkeit mit passenden Bewegungen präsentieren; der Server entscheidet weiterhin Wirkung und Timing. Ein Tag erzeugt keine fehlende Animation. [Animationen und Game Feel](skills/mgd-gamedev/references/animation-feedback.md).

## Grafik und Game Feel

[**Game Development Technique Glossary (60 Techniken)**](skills/mgd-gamedev/references/technique-glossary.md): eigenständiges, recherchiertes Fachglossar mit konkreten Prompt-Bausteinen, Anwendungszweck und Prüfbedingungen zu Materialien/Licht, Rendering, Game Feel, Animation, Welten/KI und Multiplayer/Barrierefreiheit. Nur aufgabenrelevante Zeilen laden, keine zusätzliche kostenpflichtige Abhängigkeit.

Grafikqualität beginnt bei einer konsistenten visuellen Identität, nicht beim wahllosen Hinzufügen von Effekten:

1. Referenz und Style Bible, feste Kamera, Blockout/Modeling, UV.
2. Base Color, Normal Map, Roughness, Metallic, AO, Emissive/PBR.
3. Materialien, Shader, Rigging, Bones, IK, Animation, Retargeting.
4. Licht, Soft Shadows, Depth/Height Fog, Volumetrics/Light Cookies wo unterstützt, HDRI, Reflections.
5. FX/Particles, Wind/Noise, Emissive/Bloom, Hit-/Combatfeedback, Audio, Postprocessing/Colorgrading.
6. Instancing, LOD/HLOD, Culling, Kompression, Ladepfade, Profile und reale Zielgerätetests.

Weitere Techniken: splinebasiertes und prozedurales Modeling, Cloth (optional), SSS, Planar Reflections, Facial Morphs, 2D-Layer und Sprite-Atlanten. Browser-Kompatibilität ist keine Desktop-Featuregarantie. Godot Web Compatibility als Baseline verifizieren, WebGPU/Three.js nur bei konkretem Bedarf und gemessenem Nutzen. [Grafikreferenz](skills/mgd-gamedev/references/visual-production.md) · [Wiki](WIKI/04-VISUALS.md).

## Modulare Charakterproduktion

Für Anime-/Cel-Shading und andere Stile wird ein Charakter nicht als monolithisches KI-Modell behandelt. Die neutrale, freigegebene Sechs-Ansichten-Referenz (Front, links, rechts, Rücken, oben, unten), ein rig-fähiger Körper, einzelne Haare/Fellbüschel, Kleidung, Umhänge, Ausrüstung und Materialvarianten schaffen wiederverwendbare Spielmodelle und kosmetische Skins. Tripo Studio unterstützt laut aktueller Dokumentation vier direkte Multi-View-Eingaben; Top/Down bleiben zusätzliche Blender-Referenzen. Das Tool ist optional und nur innerhalb bereits autorisierter kostenloser Ressourcen nutzbar.

Geplante lokale Builder: ReferencePack, Hair/Fur/Garment/Cape/Rig/Material Builder, Animation Manager, LOD und Export/Validator. Blender-Python und Geometry Nodes statt wiederholter KI-Generierung, vorbereitete Bone-Animation statt teurer Echtzeit-Haar-/Stoffsim, Render-/Skin-/Rig-Kompatibilitätsprüfung und echte Browser-/Mobile-/Native-Gerätetests. Keine mitgelieferten Builder oder Runtime-Garantie. [Fachreferenz](skills/mgd-gamedev/references/modular-character-production.md) · [Wiki: Charakterpipeline](WIKI/10-CHARACTER-PIPELINE.md) · [MGD 3D Artist Skill](https://github.com/MichaelGahnDESIGN/MGD_3D-Artist_Skill).

## Engines und Genres

Godot ist eine geeignete kostenfreie Standardoption, aber kein Migrationszwang. Der Kern bleibt unabhängig von der Engine:

- Godot: 2D, 2.5D, 3D, lokale/native und Web-Exports, GDScript/Resource/AnimationTree; Headless wenn nötig.
- Flutter/Flame: besonders bei bestehenden Dart/Flutter- oder 2D-Projekten.
- Webtechnologien/Three.js: nur passend zu Projekt und Gerät.
- Bestehendes Unity/Unreal: native Adapter, ausdrücklich keine pauschale Empfehlung eines kostenpflichtigen oder royalty-bearing Produkts. Lizenz/Version/Projektkosten prüfen.

Beispielgenres: Action-RPG, Tactics, TCG, Tower Defense, Strategiespiel, Racing, Adventure, Simulation. Nicht alle brauchen alle Module. [Adapter](skills/mgd-gamedev/references/engines-tools.md) · [Genre-Beispiele](WIKI/07-EXAMPLES.md).

## Studio-Methoden und Qualität

[Selektive Studio-Workflows](skills/mgd-gamedev/references/studio-research.md#selective-studio-workflow): eigene MGD-Adaption öffentlich dokumentierter Methoden aus Claude Code Game Studios (MIT), mit risikobasierter Prüftiefe, kleinen Regressionstests und kurzen Übergaben. Keine neue Abhängigkeit oder Installation.

Der Skill stützt sich auch auf veröffentlichte Engineering-Berichte und Präsentationen, u.a. Epics Gameplay Tags/Ability System, Guerrillas prozedurale Weltplatzierung, Ubisofts prozedurale Biome, Riots deterministische Replays und EA SEEDs automatisierte Spieltests. Diese Techniken inspirieren **eigenständige, lokal umsetzbare Verfahren im kleinen Maßstab**, nicht die Übernahme fremder Spiele, Assets oder Implementierungen. Keine kostenpflichtigen Tools oder AAA-Umfangsversprechen.

Frühe Vertikal-Szene, Style Bible, modulare Bibliothek, feste Szenenvergleiche, Headless-Bot-Matches, deterministische Seed-Tests, Profiling vor Optimierung und echte menschliche Playtests. Keine automatisch veröffentlichten Balanceänderungen. [Quellen und Adaptionen](skills/mgd-gamedev/references/studio-research.md) · [Wiki: Qualität](WIKI/06-QUALITY.md).

## Zusammenspiel mit MGD-Skills

| Skill | Zuständigkeit |
| --- | --- |
| [MGD DEV](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | Playbooks, Implementierung, Tests, Release |
| [MGD Todo](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | Aufgaben und Status |
| [MGD Living Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | /wissen, bestätigter Stand, Nachweise |
| [MGD Plattform-Builder](https://github.com/MichaelGahnDESIGN/MGD-Plattform-Builder) | /platform, Backend, Accounts, Berechtigungen, Admin, Datenschutz |
| [MGD AI PlayTest](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | Spielspaß und Bedienbarkeit |
| [MGD BugReport](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | Reproduzierbare Problemberichte |
| [MGD Backup](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL), [MGD ProjectClean](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL), [MGD AI Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | Backups, Cleanup, Übergabe |
| [MGD 3D Artist Skill](https://github.com/MichaelGahnDESIGN/MGD_3D-Artist_Skill) (falls verfügbar) | Spezialisierte, kostenbewusste Asset-Produktion |
| [Graphify](https://github.com/Graphify-Labs/graphify) (falls eingerichtet) | Technische Strukturkarte, keine Laufzeitabnahme |

Kein Auto-Install von Fremd-Skills, Hooks, externen Diensten oder kostenpflichtigen Abhängigkeiten. Installationsscope, Herkunft, Version, Kosten und Projektregeln prüfen. Bestehende Skills gezielt laden und keine doppelten TODO-/Wissensstrukturen erstellen.

## Token-Effizienz

Das kurze `SKILL.md` ist der Einstieg. Zehn thematische Referenzen werden nur bei Bedarf geladen. Das Wiki richtet sich an Menschen und darf nicht pauschal in den Modellkontext geladen werden.

- Erst vorhandene Systeme, Assets und Dokumentation prüfen.
- Gezielt suchen und nur relevante Dateiausschnitte lesen.
- Einmal definierte Tags, Effekte, Rigs und Modelle wiederverwenden.
- Stabile JSON-IDs, versionierte Bibliotheken, deterministische lokale Skripte und kleine Workflows statt wiederholter Neugenerierung.
- Evidence zuerst; kurze Testberichte, keine vollständigen Logs, Graphen oder Binärassets als Kontext.
- Kein allgemeines „alles umbauen“, keine neuen kostenpflichtigen Ressourcen.

## Installation und Nutzung

Der Skill ist ein portables Verzeichnis, keine eigenständige Anwendung. Installation erfolgt bewusst manuell, nicht durch automatische Hooks. Repo lesen/prüfen, den vollständigen Ordner `skills/mgd-gamedev` einschließlich references/examples in das vom jeweiligen Agent unterstützte Skills-Verzeichnis kopieren (z.B. projektlokal .agents/skills bzw. .claude/skills; die tatsächlich installierte Agent-Version prüfen). Vorhandene eigene Kopie sichern und doppelte Versionen vermeiden. Nutzung je nach Agent z.B. `$mgd-gamedev` (Codex) oder `/mgd-gamedev` (Claude Code). Native Slash-/Skill-Unterstützung hängt vom Agent ab; alternativ explizit auf SKILL.md verweisen. Es wird nichts auf dem Rechner installiert oder ausgeführt durch das Lesen dieses Repos.

Beispielprompts:

- „Nutze mgd-gamedev und plane einen kleinen, spielbaren Vertical Slice. Keine Zusatzkosten.“
- „Audit unseres Skill- und Tag-Systems, ohne bestehende Regeln umzubauen.“
- „Entwirf eine prozedurale Karte mit Seed-Prüfungen und überprüfbaren Fairnessregeln.“
- „Verbessere Lookdev und Game Feel auf der realen Godot-Browser-Szene, miss vor und nachher.“
- „Erstelle einen kostenlosen Testplan für Matchmaking, Reconnect und serverautoritatives Balancing.“

## Repository und Wiki

```
MGD-GameDev-Skill/
├── skills/mgd-gamedev/
│   ├── SKILL.md
│   ├── references/ (10 thematische Module)
│   └── examples/ (illustrative, nicht ausführbare JSON-Daten)
├── WIKI/ (ausführliche menschliche Anleitungen)
├── AGENTS.md
├── CLAUDE.md
├── version.json
├── CHANGELOG.md
├── ROADMAP.md
└── LICENSE
```

[Wiki-Startseite](WIKI/README.md) · [Erste Schritte](WIKI/01-START.md) · [Architektur](WIKI/02-ARCHITECTURE.md) · [Gameplay](WIKI/03-GAMEPLAY.md) · [Visuals](WIKI/04-VISUALS.md) · [Welten und Multiplayer](WIKI/05-WORLDS-ONLINE.md) · [QA](WIKI/06-QUALITY.md) · [Beispiele](WIKI/07-EXAMPLES.md) · [Zusatzkosten und MGD-Workflow](WIKI/08-WORKFLOW.md) · [Studio-Recherche](WIKI/09-RESEARCH.md) · [Modulare Charakterpipeline](WIKI/10-CHARACTER-PIPELINE.md).

## Status, Sicherheit und Support

**0.1.1 Pre-Alpha (Dokumentationsstand, kein veröffentlichter Release-Tag behauptet).** Dies ist ein Wissens-/Workflow-Skill mit Beispiel-Datensätzen, keine Game Engine, kein funktionsfähiger Skill-Editor, kein fertiges Multiplayer-Framework. Kompatibilität, Laufzeit, tatsächliche Installation im Agenten und fremde Engine-Builds müssen im Zielprojekt getestet werden. Kein automatischer Deployment, keine privaten Projektinformationen, keine kopierten geschützten Assets/Implementierungen. Keine zusätzlichen Kosten.

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Prüfe Funktionen, Anleitungen, Lizenzbedingungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Beispiele decken nicht alle Systemumgebungen und Anwendungsfälle ab.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Individuell beauftragter Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt. Er ist keine Abhängigkeit des Skills.
<!-- MGD-USAGE-SUPPORT:END -->

## Lizenz und Anbieter

MIT, siehe [LICENSE](LICENSE). Fremde Projekte, Logos, Assets und Dokumentationen bleiben unter ihren jeweiligen Lizenzen. [Michael Gahn DESIGN](https://michael-gahn.de/) · [Kontakt](https://michael-gahn.de/kontakt/) · [Impressum des Anbieters](https://michael-gahn.de/impressum/).
