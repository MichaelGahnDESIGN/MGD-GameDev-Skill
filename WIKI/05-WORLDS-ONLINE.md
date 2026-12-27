# 05 · Prozedurale Welten, KI, Multiplayer und Plattform

[Wiki](README.md) · [QA](06-QUALITY.md)

## Welten
Ein Biomeintrag kann Palette, Gelände, tagbasierte Assetpools, Vegetation, Gegner, Wetter, Sound, Spawnregeln, Gefahren und Beleuchtung referenzieren. Ein Seed und eine Version machen das Ergebnis reproduzierbar. Generatoren schlagen vor, Validierung entscheidet. Prüfen: Wege, Spawnpunkte, Ziele, Ressourcen, Deckung/Sicht, Kollision, Fairness, Grenzwerte. Feste Level/Tracks mit variierender Ausstattung sind oft kostengünstiger als vollständig neue Topologien. Grafisches Instancing darf keine kollidierenden Objekte unsichtbar machen. [Worlds & AI](../skills/mgd-gamedev/references/worlds-ai.md).

## NPCs und Spielerzahl
Bots können Spielerplätze füllen, neutral/feindlich agierende NPCs bleiben separate Entitäten. State Machines/Utility/Behavior Trees je nach Komplexität. Keine versteckten Buffs als Standard, AI verwendet dieselben Aktionsregeln. Reproduzierbare Seeds und begrenzte Entscheidungstime; variable Schwierigkeiten nur mit transparentem Design. Private Lobbys, Training, Solo/Coop, Reconnect und Modusregeln unterstützen kleine Spielerzahlen.

## Netzwerkfluss
1. Identität und Spielmodus prüfen, validiertes Loadout und Matchraum reservieren.
2. Kurzes, einmaliges Ticket mit Match/Spieler/Server verwenden; private API, verschlüsselte Verbindungen und Limits.
3. Server prüft Eingaben/Simulationsregeln, sendet Events oder Snapshots; Client visualisiert.
4. Reconnect mit frischem Ticket und Snapshot; Timeout und Bot-Übernahme explizit.
5. Resultat via authentifizierte Service-Schnittstelle idempotent finalisieren. Keine Bewertung oder Währung aus untrusted Client.

REST/WSS ist oft einfach für kleine Browser-/Tactics-Spiele; bei Echtzeit/hohem Inputtempo Latenz und TCP-Stalls messen. Headless/Native Spielserver nur nötig, wenn Anforderungen es rechtfertigen; offline reicht lokaler Save. Plattform/Editor getrennt von öffentlichem CMS; Rollenrechte serverseitig, URL-Pfad kein Sicherheitsgrenzwert. Kleine modulare Backend-Architektur, kein zusätzlicher bezahlter VPS ohne neues Mandat.

Accounts: interne und öffentliche ID getrennt, Freundes-/Blockregeln, Spielprofile/Ranked-Rating getrennt, Sessions, verifizierte E-Mail, optionale TOTP-Einrichtung (QR), privilegierte Rollen stärker abgesichert. E-Mail-Code allein keine starke MFA. Wallet ledger, eindeutige Resultat-/Reward-IDs und atomare DB-Updates. Cosmetics nicht als Wettbewerbsstärke, gerade bei Primär-/Sekundärskills. Mod-/Admin-Capabilities und Audit, Rollback/Content-Pinning, Testaccounts und echte Monitoringdaten. [Platform & Multiplayer](../skills/mgd-gamedev/references/platform-multiplayer.md).