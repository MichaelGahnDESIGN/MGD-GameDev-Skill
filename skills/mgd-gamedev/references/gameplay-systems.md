# Data-driven gameplay: typed tags, events, effects, skills and editor

## Core contract

Definition (versioned, immutable) -> eligibility/unlock -> selected loadout -> validated command -> authoritative simulation -> event(s) -> registered effect handler -> new state -> presentation and persistence. Separate definitions from runtime instances, public and private state, and from actual unlocked entitlements. Avoid one custom script per simple ability; use typed compositions and introduce a handler once for a novel mechanic. No arbitrary eval, native scripts, SQL or unsafe expression execution through editor.

## Tag registry

Use stable IDs, case normalization, aliases/localization, explicit domain and allowed entity types; names can change without rewriting IDs. Separate descriptive/search labels (Flame, Burn, Shock, Joy) from technical tags (anim.attack.sword, status.burn, vfx.fire.projectile, emotion.fear, effect.buff). Example UI aliases Tag-A-Sword, Tag-D-Shield, Tag-E-Burn. A descriptive tag never directly executes mechanics. Domains: skill, role, element, status, effect polarity (buff/debuff/neutral), emotion, animation, rig, socket, equipment, surface, biome, object, NPC, audio, VFX, quality, asset. Distinguish target state from caster animation; emotion is presentation unless explicit gameplay status. Use allOf/anyOf/noneOf filters, exact matches by default; parent/child fallback explicitly authorized; explicit excludes win. Typed eligibility rules validated server-side; tags never grant admin authorization. Autocomplete, faceted search, labels, synonyms, usage report, deduplication, migration, batch import, versioned registry; conflict/error checks. Avoid database query per frame, compile lookup tables. See animation reference for resolver.

## Event and effect builder

Every event has stable type, source, target(s), instance/event ID, tick/turn, sequence, content version and payload schema; optional cause chain and parent effect. Register handlers for allowed types and enforce deterministic order, depth/work budget and deduplication. Model effect as trigger + condition + target selector + typed effect + timing + presentation. Triggers cast/hit/damage/turn_start/turn_end/defeat/draw/enter_zone/item_use/timer/threshold/finish; don't emit the same event twice. Distinguish intent -> validate -> cost/commit -> resolve -> emit -> cleanup; specify interrupts/refunds, targeting and idempotence.

| Effect family | Fields |
| --- | --- |
| Damage, healing, resource | source/target, kind, amount/formula, cap, defense, rounding |
| Stat modifiers | stat, flat/percent/multiplicative kind, order, lifetime, snapshot |
| Status | definition, duration/tick, stacking/refresh/replace/immune, removal |
| Absorb/shield | pool, priority, eligible damage, remaining, expiry |
| Periodic/conditional | interval, trigger, conditions, max repeats, guard/cause |
| Card/game operations | draw, discard, move zones, create token, reveal, shuffle; zone/visibility/ownership rules |
| Movement/world | move/knockback, spawn, resource production, interact/checkpoint; collision/path rules |

Start with a bounded small set. A skill can contain multiple effects, including opposing polarity for different targets. Variables are allowlisted typed paths (caster.atk, caster.satk, target.hp, target.hp_max, event.amount, match.round, local declared parameter). Use structured expression AST or limited grammar with numeric units, literals/paths, + - * safe division, min/max/clamp and boolean conditions. Validate types, range, divide zero, finite, reference ownership, saturating bounds and max expression complexity. No user-authored arbitrary code; Lua/mod scripting only after separate secure sandbox and project need, not default. Specify snapshot vs recompute, stacking and rounding. Separate raw damage from damage after mitigation and final applied HP. Example flat +5 and +1% max HP: choose/order explicitly, (100+5)*1.01=106.05 before rounding; define current HP policy, not auto-heal exploit. Example fire skill: damage coefficient and burn status are separate; duration, ticks, damage bases and defense are separate fields. A shield SDEF buff is not absorb unless defined; percentage points vs relative percent must be explicit. Exact formulas/values left to playtests.

Arena seconds/meters/fixed tick vs tactics rounds/turns/fields/AP vs card phases, stack/priority/rules. No automatic unit conversion; use per-game variants and deterministic timing. Do not bind logic to animation events or render FPS. TCG hidden-state redaction and random seeds are server/private rules; effect draw/defeat event must respect ownership/zone/priority and deck constraints. Turn queues and effects must terminate.

## Character design and slots

Attributes: internal ID, name/localization, HP/max HP, mana/MP/max, ATK, DEF, SATK, SDEF, initiative, movement, action budget, range, regeneration, optional crit/accuracy/evasion/resistance/cooldown reduction. Only use values needed. Define damage classes, resource limits, status durations and stack policy, immunity/counterplay; avoid unavoidable control chains. Assign compatible roles/weapons or explicit character IDs. Global skill catalog with individually shaped trees (referenced nodes, prerequisite edges, rank/choice rules, no cycles). Account and/or character progress according to project, not implicit power gain. Separate unlock, select, equip, active/passive/reactive, consumable and cosmetic slots. Match snapshot with pinned definitions and loadout; no midmatch progression advantage. Competitive slot/point budgets, accessibility and equivalent options; normalize unlock pools if needed to avoid grind advantage. Cosmetics never change hitbox/timing/critical visibility.

## Content editor UX

Forms for icon/image, name, localization, description/lore, tags, eligible characters, slot/class, effect cards (add/duplicate/reorder/delete), explicit variables/units/conditions, timing/stack/resource/cooldown, audio/animation/VFX binding, tree node graph, per-mode parameters. Generate truthful mechanical tooltips from data plus distinct authored lore. Templates can reference immutable version or explicit copy. Preview raw and resolved results, timeline with sample values, available characters and missing clips. Schema validation, negative cases, sandbox/balancing simulator, publish with permission + version + audit, running matches pin previous content. Media uploads only approved format, bounds and provenance. No editor direct DB access, no arbitrary code, no production test rewards. Preserve existing workflow and native engine tooling.