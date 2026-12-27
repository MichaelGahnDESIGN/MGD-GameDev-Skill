# 02 · Architektur, Design und Produktion

[Wiki](README.md) · [Gameplay](03-GAMEPLAY.md)

## Kleine Planung, klares Spiel
Beginne mit vier Fragen: Was tut der Spieler häufig? Warum macht es Spaß? Wie erkennt er Konsequenzen? Wie entsteht eine sinnvolle Wahl? Ein Realtime-Spiel kann Ausweichen, Kombinieren und Trefferfeedback priorisieren, ein rundenbasiertes Positionierung und Planbarkeit, ein Karten-Spiel Deckentscheidung und Auflösung. Der erste Prototyp enthält nur notwendige Mechanik. Ein hochwertiges Diorama/Level ist die grafische Referenz, nicht schon eine große Welt.

| Entscheidung | Beispiel für Prüfkriterium |
| --- | --- |
| Plattform/Input | Zielbrowser oder reale Mobilgeräte, Tastatur/Controller/Touch gemäß Ziel |
| Perspektive | Gegner, Kollision, Interaktion und UI klar sichtbar |
| Scope | kleine vollständige Kernschleife, keine dekorative Überkomplexität |
| Stil | konsistente Palette/Silhouetten/Materialien, feste Vergleichskamera |
| Budget | messbare Frametime, Speicher und Ladezeit auf Zielgerät |
| Regeln | eindeutige Einheiten, Ressourcen, Gegenmaßnahmen, verständlicher Tooltip |

## Architektur als Vertrag

Input -> Command -> Simulation -> Events -> Presentation. Der Zustand ist keine UI-Komponente, ein Animationsevent ist keine Schadensentscheidung. Data definitions beschreiben Inhalte; Runtime instances besitzen aktuelle Werte. Persistenz speichert erforderliche Zustände, nicht jeden Renderframe. Ein Online-Spiel benötigt stärkere Serverautorisierung; ein Offline-Spiel braucht nicht automatisch ein Backend.

## Stufenweise Tooling
Zuerst Datenformate und ein kleiner Importvalidator, dann einfacher Inspector/Formular, danach visueller Effekt-Builder, Tree-/Karteneditor und Testmodus wenn regelmäßig neue Inhalte erstellt werden. Ein dediziertes Studio ist sinnvoll, wenn Inhaltserstellung/Live-Ops einen realen Nutzen bringen, nicht zwingend für jeden Prototyp.

## Engine und Ressourcen
Godot-first bei freier Wahl, bestehendes Flutter/Flame, Web- oder Engine-Projekt jedoch erhalten. 2D, 2.5D und 3D nach Zielkamera und Produktionsaufwand anhand echter Szene vergleichen. Verwende lokale Skripte und modulare Quellen. IDs/Versionen sichern, Berechtigungen prüfen, keine privaten Daten im Repo. [Technische Referenz](../skills/mgd-gamedev/references/production.md) und [Engine-Adaptionen](../skills/mgd-gamedev/references/engines-tools.md).