---
name: mgd-gamedev
description: Plan, implement, audit and improve original games in Godot, Flutter/Flame, web engines, or an existing game engine, including game design, data-driven skills/cards/items/effects, tags, NPCs, procedural worlds, 2D/2.5D/3D assets, shaders, animation, multiplayer, tools, balancing, performance, accessibility and playtesting. Use for game architecture, content editors, gameplay systems, game feel, game production, or game project reviews.
---

# MGD GameDev

Build original games and preserve existing game designs, engines, assets and validated rules. Prefer small playable increments, no additional spending, reusable local automation and measurable quality. Do not copy distinctive existing games, levels, assets, melodies or interfaces. Treat examples as illustrations, not default game rules.

## Workflow

1. Read project AGENTS.md, current living documentation, TODO and known architecture. Check Git status and existing changes. If Graphify is installed and current, query the relevant structure; do not generate or install it silently. Identify engine/version, platform, genre, existing license, constraints, cost and goals. Do not replace working systems merely to implement this skill.
2. Select the smallest relevant reference below, then write a short playbook: goal, input/output contract, scope, ordered steps, evidence and stop conditions. Use existing tools and code first. Verify exact engine/version and current official docs for implementation. Keep mechanics, persistence, content data, runtime and presentation distinct.
3. Prototype a vertical slice and validate actual playability before expanding content. Prefer typed, versioned data, deterministic tests and explicit IDs; use engine-native facilities where suitable. Do not build an elaborate editor, ECS, graph or network service without concrete benefit.
4. Implement only authorized scope. Validate schema/effects, animation compatibility, gameplay authority, assets/licensing, actual browser/device performance, accessibility and security as applicable. Never let a tag, UI element, untrusted script or client determine privileges, currency or authoritative competitive results. Keep test matches and debug tools isolated from production. No release, live deployment, new paid service, dependency/hook installation or destructive action without appropriate authorization.
5. Playtest, capture compact evidence, update existing TODO and living documentation; refresh configured Graphify under project rules when possible. Distinguish plans, code, tests, build, release and live verification. Report untested features and risks. Do not claim AAA scope or guaranteed FPS.

## Load only relevant references

| Task | Reference |
| --- | --- |
| Game loop, architecture, engine choice, vertical slice, production, MGD skills | [Production](references/production.md) |
| Generic tags, effect builder, attributes, cards, skills, buffs, events, UI and editor | [Gameplay systems](references/gameplay-systems.md) |
| Rigging, animation tags, VFX, emotions, audio and game feel | [Animation and feedback](references/animation-feedback.md) |
| Standard character/NPC animation roles, minimum clip set, animation binding and QA | [Character animation catalogue](references/character-animation-catalog.md) |
| 2D/2.5D/3D, modeling, PBR, shaders, lighting, quality levels, optimization | [Visual production](references/visual-production.md) |
| Character reference views, modular hair/fur/garments, skins, rig/export automation | [Modular character production](references/modular-character-production.md) |
| Procedural worlds, NPCs, generators, pathfinding and AI | [Worlds and AI](references/worlds-ai.md) |
| Multiplayer, platform, accounts, data, moderation, economy and security | [Platform and multiplayer](references/platform-multiplayer.md) |
| Tests, balancing, playtesting, accessibility, profiling and release | [Quality and verification](references/quality-verification.md) |
| Engine adapters and zero-additional-cost stack | [Engines and tools](references/engines-tools.md) |
| Technical vocabulary, 60 techniques, copyable task prompts and acceptance checks | [Technique glossary](references/technique-glossary.md) |
| Publicly documented studio techniques, selective workflow, scope-specific review and evidence | [Studio research](references/studio-research.md) |

Use illustrative [effect example](examples/effect-definition.json) and [tag registry](examples/tag-registry.json) only as data-shape examples; not a runnable engine or finalized schema.

## Cost, privacy and context discipline

Use only tools available at no additional cost for this specific project, with checked licenses and capacity. Prefer local/free tools. If a cloud quota, hosted service, royalty, paid asset, API or hardware upgrade could incur cost, do not recommend it as a dependency; use an existing authorized resource or omit the feature. Never assume a free tier is sufficient. No protected asset downloads, no secret/player data in repos or model context. Store only general reusable knowledge in public skills.

Use targeted search, one small patch, one meaningful test, compact logs, pinned assets/content, deterministic generators, shared references and short state handoffs. Do not load all modules, entire repos, binary files or verbose logs by default. Coordinate with available MGD companions; preserve their separate scopes.