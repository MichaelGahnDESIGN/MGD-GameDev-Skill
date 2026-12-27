# 01 · Einstieg und Installation

[Wiki](README.md) · [Weiter: Architektur](02-ARCHITECTURE.md)

## Für wen?
Kleine Teams, Soloentwickler und KI-Agenten, die ein originelles Spiel bauen oder bestehende Spiele gezielt verbessern. Der Skill ist Arbeitswissen, kein Plugin, kein fertiges Framework, kein Spiele-Generator. Eine eigene Game Engine wird nicht mitgeliefert.

## Voraussetzungen
Eine vorhandene Agenteninstallation, Projektzugriff, passende Engine/Editor und ein lokaler Testweg. Godot + Blender sind kostenlose Optionen. Bestehende Engine und Daten nicht ersetzen. Kein Internet oder zusätzlicher Dienst notwendig, um die Texte zu lesen. Für neue Tools erst Herkunft, Lizenz, tatsächliche Kosten und Zustimmung prüfen.

## Installation
1. Repo prüfen, geeigneten Commit/Version auswählen. Den vollständigen Ordner [skills/mgd-gamedev](../skills/mgd-gamedev/) mit SKILL.md, references und examples kopieren.
2. In das passende Skills-Verzeichnis des Agents (z.B. projektlokal .agents/skills oder .claude/skills; geltende Agent-Version prüfen). Vorhandene Anpassung sichern, keine Duplikate oder stillen Überschreibungen.
3. Je nach Agent den Skill explizit mit $mgd-gamedev, /mgd-gamedev oder über Pfad zu SKILL.md aufrufen. Bei fehlender Unterstützung kann AGENTS.md den Skill referenzieren.
4. Zum Aktualisieren Herkunft und Diff prüfen, eventuell lokalen Pin beibehalten, nur autorisierte Version ersetzen. Keine Git-Hooks/Install-Scripte oder externen Dienste durch den Skill automatisch.

## Erster Auftrag
„Nutze MGD GameDev. Plane einen kleinen 2D/3D-Vertical-Slice mit einem Charakter, einer Umgebung, einer Kernmechanik, einem klaren Prüfziel und null zusätzlichen Kosten. Lies vorhandene Projektregeln, schreibe einen kurzen Plan und halte offene Entscheidungen fest.“

Erwartetes Ergebnis: Ziel/Scope, kleine Kernschleife, Testszene, ausgewählte Referenzen, offene Werte und Nachweise. Nicht erwartbar: sofort ein AAA-Spiel, automatisch installierte Engine, produzierter Multiplayer-Dienst oder alle möglichen Systeme. Ist ein Projekt schon vorhanden, liefert der Skill zuerst ein Inventar der relevanten Teile und passt vorhandene Komponenten weiter an.

## Entscheidungshilfe
- Prototyp: einfache Form, Platzhalter aus eigenen/erlaubten Quellen, Kernregeln.
- Vertical Slice: representative Darstellung, Sound, Spielgefühl, UI und Performance.
- Alpha: ausgewählte vollständige Funktionen, echte Spieltests; Beta/Release erst nach QA.
- Kosten: lokale Capacity zuerst; keine neue kostenpflichtige Abhängigkeit.
- Nachweis: Plan, Code, Build, Test, Release und Live sind unterschiedliche Stände. Verweise auf konkreten Test statt „funktioniert“.

[Produktionsreferenz](../skills/mgd-gamedev/references/production.md), [Engines und Tools](../skills/mgd-gamedev/references/engines-tools.md).