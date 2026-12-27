# Game production, architecture and agent workflow

## From idea to validated game

- Define audience, platform, target input/devices, session length, core fantasy, accessibility, loop (action -> feedback -> choice -> reward -> repeat), differentiation, and the smallest satisfying playable slice. A high-quality two-character scene is often more informative than a massive roster of placeholder assets.
- Distinguish concept, prototype (mechanics), vertical slice (one representative polished playable flow), pre-alpha, alpha, beta, release/live. Set measurable exit criteria and test on target hardware. Do not equate asset count with quality.
- Pick 2D for constraints/art style; 2.5D for 3D geometry with controlled camera or layered 2D; full 3D for depth/camera/physical needs. Art-production time for directions and animation frames may outweigh 3D reuse. Compare a real scene rather than picking by trend.
- Design pillars, concise mechanics spec, style bible (silhouette, palette, materials, lighting, UI, camera), input map, data/content contract, budgets, and risk list. Agree on values and units; preserve confirmed requirements. Mark speculative ideas explicitly.
- Use grayboxing before polished assets. Test movement, timing, readability and accessibility first. Approve a fixed camera/look development scene, then automate repeatable content. Timebox spikes; keep improvement/regression evidence.

## Modular architecture

Separate input/commands, simulation/rules (plain data and deterministic functions where possible), presentation (render/animation/audio/UI), persistence and network/platform. Use interfaces/adapters over engine-specific data; avoid premature abstractions. Prefer composition/focused components, state machines, finite events and dependency inversion; ECS/data-oriented systems only when actual scale/profile needs them. Use engine scenes/prefabs and native tooling instead of rebuilding an engine. Do not synchronize every frame to a DB. Maintain explicit ownership/lifetime and cleanup for nodes, listeners, timers, pooled objects, jobs and sessions.

Simulation time differs from render time: fixed simulation step when necessary, independent visual interpolation; turns/actions/stack resolution for tactics/card games, explicit units. Use command IDs, event sequence and authoritative checkpoints; version data, seeds and save formats. Use isolated synthetic data in tests. Maintain migration and rollback plans; no silent live schema changes.

## Reusable production pipeline

Content IDs -> typed schema -> small editor/forms if needed -> validation -> import/generate -> preview -> sandbox test -> review -> immutable release. Active matches/save files reference compatible versions; rollback content separately from progression/wallet. Modular kits, stable asset registry, parametric scripts, shared rig/material profiles, variant pools and presets reduce cost. Version source vs optimized exports. Large files in authorized library/storage; only small manifests and source scripts in Git where appropriate. Never push local-only data, backups, proprietary assets not cleared for redistribution, player info or credentials.

## Companion skills (optional availability; obey project rules)

| Need | Companion |
| --- | --- |
| Feature planning, tests, Git, release/readiness | [MGD DEV](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) |
| Task tracking, no second TODO list | [MGD Todo](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) |
| /wissen, living documentation, evidence, project handoffs | [MGD Living Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) |
| Search existing structure using Graphify; no fabricated graph | [Graphify](https://github.com/Graphify-Labs/graphify) |
| Accounts, backoffice, privacy, role-based platform, Docker | [MGD Plattform-Builder](https://github.com/MichaelGahnDESIGN/MGD-Plattform-Builder), /platform only scope needed |
| Original assets, rigging, look development | [MGD 3D Artist Skill](https://github.com/MichaelGahnDESIGN/MGD_3D-Artist_Skill) (if available); [modular character production](modular-character-production.md) |
| Real playtest and bug evidence | [MGD AI PlayTest](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL), [MGD BugReport](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) |
| Backup ahead of risk, cleanup, handoff | [MGD Backup](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL), [MGD ProjectClean](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL), [MGD AI Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) |
| Optional focused methodology | ECC, Superpowers, Serion89/gamedev only when available, verified provenance, license, costs, no overlapping workflow; no installation by default |

Follow existing AGENTS and /wissen cycle. Use original skill instructions on demand, not all companion SKILL.md files. Companion install/update, hooks, global scope and external access need consent; no duplicate or stale installations. /todo tracks actual work, /wissen distinguishes decisions, verified status and open questions, Graphify is a derived structural map, not runtime proof. Project-specific source of truth supersedes examples. Use a short evidence table and next steps after each unit.

## Token/cost controls

Inventory first; reuse code/assets and existing tests; narrow source excerpts; cache stable schemas/identifiers; deterministic scripts for repetitive content; batch small tasks, compare one change at a time; don't put binary assets, full logs, entire graph or repeated conversation in context. Summarize evidence with relevant errors and links. Avoid paid inference and generation by default, prioritize original local assets, rights-cleared free resources, and existing capacity. Budget tokens, runtime, disk, bandwidth and time separately. An already paid subscription does not imply free API credits.