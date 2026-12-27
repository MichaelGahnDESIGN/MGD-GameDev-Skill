# Game Development Technique Glossary · 60 practical techniques

Independent, original reference for game developers and coding agents. Research date: 2026-12-27. Not a reconstruction of another author's glossary. All examples are prompts, not implemented features, benchmark results or universal recommendations. Use only a handful of relevant techniques per task; prefer built-in engine facilities, local free tooling and already authorized assets. Verify engine/version, renderer, platform, licenses and measured device budget before implementation. Never add a paid dependency or copy protected assets/code.

## Prompt prefix and quality gate
Prepend: "In the existing project, using its current engine/version and project rules, implement only the requested technique. Preserve gameplay authority and input/accessibility parity; use free existing tooling, produce a small test scene or test, report actual measured results and limits. Add an adjustable or cheaper fallback where necessary."

A technique name is a starting point, not a complete spec. State visual reference, target camera/device, interaction, budget, expected change and acceptance test. For web/mobile start with the cheapest viable version; evaluate one effect at a time with the same camera and content. Do not promise photorealism/AAA quality or unsupported renderer features. The following prompt fragments are original implementation requests.

## 1. Materials, light and atmosphere (10)
| Technique | Purpose | Copyable prompt fragment / acceptance |
|---|---|---|
| PBR | Coherent material response to light. | Use base color, roughness, metallic and normal parameters; verify neutral lighting and material separation. |
| Normal map | Fine surface detail without extra mesh geometry. | Bake or author tangent-space normals; check seams, tangent convention and grazing light. |
| Roughness map | Vary reflection sharpness across a surface. | Separate glossy/worn/matte areas; inspect at intended camera and correct data texture color space. |
| Ambient occlusion (AO) | Contact and crevice shading. | Use subtle baked AO for static assets; avoid double-darkening under dynamic light. |
| Emission and bloom | Highlight magical or luminous surfaces. | Give emissive materials restrained bloom, test against dark/bright backgrounds; fallback to sprite/mesh glow. |
| Volumetric fog | Depth and light scattering through air. | Add local fog where supported; compare depth/height fog or layered cards on cheaper profiles, preserve target visibility. |
| Light cookies | Patterned illumination without complex geometry. | Project shaped light where supported; use baked/procedural pattern fallback; measure GPU cost. |
| HDRI / environment lighting | Cohesive sky and ambient reflection. | Use locally made or license-verified environment map; balance exposure and light direction. |
| Soft shadows | Natural grounding and penumbra. | Tune shadow distance, bias and resolution; compare baked/blob/contact alternatives and prevent shimmering. |
| Color grading / tone mapping | Consistent palette and dynamic range. | Set deliberate exposure and color grade; compare skin, environment and UI contrast across target screens. |

## 2. Technical art and rendering optimization (10)
| Technique | Purpose | Copyable prompt fragment / acceptance |
|---|---|---|
| LOD / HLOD | Reduce mesh complexity at distance. | Create tiered meshes or grouped proxies; verify silhouette and transitions at game-camera distance. |
| Frustum culling | Skip objects outside camera view. | Verify engine culling and bounds before adding custom logic; compare draw statistics. |
| Occlusion culling | Avoid rendering hidden geometry. | Enable only in suitable scenes/renderer; test camera motion and overhead against an uncullable baseline. |
| Instancing / MultiMesh | Draw repeated geometry efficiently. | Share mesh/material and instance transforms; chunk spatially to preserve culling; inspect draw calls. |
| Texture atlasing / packing | Reduce texture switches and storage. | Pack suitable images with padding/mips; preserve color spaces and avoid bleeding; measure memory. |
| Texture compression and streaming | Reduce memory and download cost. | Choose supported formats and resolution tiers; measure loading, memory and visible quality on real devices. |
| Baked lighting | Replace some expensive real-time lighting with precomputed data. | Bake static geometry lighting; keep dynamic actors readable and compare build size plus runtime cost. |
| Reflection probes | Approximate surrounding reflections. | Use bounded shared probes where available; compare against static environment fallback. |
| Vertex wind / procedural noise | Animate vegetation or surface detail efficiently. | Animate vertices with bounded noise and stable phases, preserve collision rules and static fallback. |
| Overdraw / particle budget | Avoid expensive overlapping effects. | Profile translucent layers, pool/limit particles and cap emitters; retain gameplay telegraphs at low quality. |

## 3. Game feel and responsive combat (10)
| Technique | Purpose | Copyable prompt fragment / acceptance |
|---|---|---|
| Coyote time | Grace window after leaving a ledge. | For a jumping game, add a configurable short grounded grace period; test ledge edges and repeated jumps. |
| Input buffering | Remember slightly early inputs. | Buffer eligible actions briefly and consume once when valid; reject stale inputs and test edge cases. |
| Variable jump height | Give players control over jump arc. | Adjust jump release behavior consistently in simulation; test minimum/maximum jump and obstacles. |
| Corner correction | Reduce frustrating near-miss collisions. | Allow very small validated correction in appropriate platformers; never pass walls or grant movement exploits. |
| Acceleration/deceleration curves | Make movement feel controlled. | Tune movement response, stop distance and analog parity; test keyboard, touch and gamepad. |
| Hit stop | Emphasize impact with brief presentation pause. | Use visual-only local impact emphasis in online play; do not pause authoritative ticks or cooldowns. |
| Screen shake / impulse | Convey force or impact. | Use bounded camera impulse with intensity/off toggle; preserve aiming, readability and accessibility. |
| Anticipation / recovery | Make action timing readable and counterable. | Add distinct wind-up, impact and recovery phases synchronized to validated action timing. |
| Telegraphing | Warn of danger before it resolves. | Display clear shape/icon/audio cue before an attack; low-detail mode retains the same gameplay information. |
| Haptic feedback | Communicate events through vibration. | Map short optional patterns to confirmed events; provide intensity/off and visual alternatives; test supported devices. |

## 4. Animation and character pipeline (10)
| Technique | Purpose | Copyable prompt fragment / acceptance |
|---|---|---|
| Skeletal rig / skinning | Deform a character using bones. | Use shared rig conventions, verified weights and clean deformations; test extremes and attachments. |
| Retargeting | Reuse animation across compatible rigs. | Map bone roles/rest poses and retarget clips; inspect contacts and proportions rather than assuming compatibility. |
| Inverse kinematics (IK) | Place limbs at targets. | Add foot/hand IK where supported and needed; clamp, smooth and test slopes/weapon contacts. |
| Animation state machine | Organize state transitions. | Define locomotion/attack/reaction states and legal transitions; ensure interruption and fallback behavior. |
| Blend spaces | Blend between motion clips. | Blend idle/walk/run/directions with speed/angle; check foot sliding and abrupt turns. |
| Animation layering | Combine motion and upper-body actions. | Use bone masks/additive layers where appropriate; verify conflict with hit reactions and rig variants. |
| Root motion / in-place motion | Manage animation-driven or simulated displacement. | Choose one movement authority; preserve network collision and desired distance; compare actual displacement. |
| Facial blend shapes | Convey emotions with morph targets. | Add a small reusable expression set; validate deforming mouth/eyes, LOD and missing-target fallback. |
| Secondary motion | Natural motion in hair, cloth, tails. | Prefer baked bone/curve animation on constrained devices; optional simulation only after profiling. |
| Attachment sockets | Attach weapons and effects reliably. | Define named bone/socket conventions and local transforms; test left/right, skin and animation compatibility. |

## 5. Worlds, AI and economy (10)
| Technique | Purpose | Copyable prompt fragment / acceptance |
|---|---|---|
| Seeded procedural generation | Produce reproducible variation. | Use explicit seed and generator version; verify determinism in intended environment, connectivity and fairness. |
| Modular biome kit | Generate distinct worlds from curated assets. | Define biome-specific asset pools, placement rules, optional landmarks and validated fallback layout. |
| Spline placement | Build paths, rivers and curves. | Generate paths from authored/seeded spline rules with collision, crossings and navigation checks. |
| Poisson-disc sampling | Distribute objects with minimum spacing. | Place compatible props using minimum-distance sampling and exclusion masks; verify spawn/path rules. |
| Spatial partitioning | Reduce candidate queries. | Index entities by grid or suitable tree; compare query cost and edge correctness against brute force. |
| A* pathfinding | Find a cost-aware route. | Use existing pathfinding with valid heuristic and bounded queries; test unreachable paths, obstacles and costs. |
| Utility AI | Choose actions by scored needs. | Define small bounded action set and scores; respect same visibility, costs and timing as players. |
| Behavior trees / FSM | Structure NPC responses. | Use a simple state machine or tree with timeouts and fallback; test unreachable targets and transitions. |
| Pity timer | Bound bad-luck streaks in selected reward systems. | Only if project permits, define exact guarantee threshold, reveal all effective chances/conditions before claim, prevent duplicate grants; no paid random rewards or pressure by default. |
| Deterministic effect pipeline | Make damage/effects predictable and testable. | Version typed events, modifiers, priority, caps and rounding; test stacking and simultaneous triggers, no arbitrary scripts. |

## 6. Multiplayer, UI and quality (10)
| Technique | Purpose | Copyable prompt fragment / acceptance |
|---|---|---|
| Fixed timestep | Stabilize time-dependent simulation. | Separate fixed simulation ticks from rendering; bound catch-up steps and test at different FPS. |
| Snapshot interpolation | Smooth remote entity movement. | Interpolate authorized state snapshots with bounded buffers; test latency, jitter and teleport corrections. |
| Client prediction / reconciliation | Reduce perceived own-movement latency. | Predict only allowed local movement, reconcile with server acknowledgement; test divergence and corrections. |
| Server authority | Prevent client-controlled competitive outcomes. | Validate actions, position, costs, cooldowns and result on server; reject invalid or duplicate commands. |
| Interest management | Limit network state to relevant entities. | Filter per participant/team/sight, include no hidden position data; test adversarial requests and reconnect. |
| Object pooling | Reuse frequently spawned short-lived objects. | Pool only measured hotspots; fully reset state, bound maximum count and compare allocation spikes. |
| Device-independent input actions | Offer equivalent controls across devices. | Bind named actions to keyboard, mouse, touch and gamepad; support remapping, focus and conflicts. |
| Redundant visual cues | Make information accessible without depending on color. | Add shape/icon/text with color and configurable contrast/scale; test against representative environments. |
| Reduced motion / sensory options | Avoid unwanted intense animation or vibration. | Provide controls for shake, flashes, particles, haptics and motion; preserve critical gameplay feedback. |
| Profiling and vertical slice | Validate playability and performance before scale. | Test a representative small scene on real target hardware; report CPU/GPU frame time, memory, load and failures before mass production. |

## Public source map and verification boundaries
The sources support the underlying concepts; the prompt fragments, feature selection, fallback and test criteria are our independent recommendations. No claim that every engine/renderer offers every technique natively. Verify current official documentation for Godot, Unity, Phaser, Three.js, Roblox or any other engine before applying.

- [Godot: Optimizing 3D performance](https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html) — culling, rendering costs and optimization; [source](https://github.com/godotengine/godot-docs/blob/master/tutorials/performance/optimizing_3d_performance.rst).
- [Godot: AnimationTree](https://docs.godotengine.org/en/stable/tutorials/animation/animation_tree.html) — state transitions and animation blending.
- [Godot: Controllers, gamepads and joysticks](https://docs.godotengine.org/en/stable/tutorials/inputs/controllers_gamepads_joysticks.html) — analog inputs, deadzones and optional haptics.
- [Godot: jitter, stutter and input lag](https://docs.godotengine.org/en/latest/tutorials/rendering/jitter_stutter.html) — physics/render frequency and interpolation tradeoffs; use matching stable version in implementation.
- [Blender: Principled BSDF](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html) — material properties; use manual matching installed Blender version.
- [Madeline Thorson: Celeste game-feel notes (public thread mirror)](https://threadreaderapp.com/scrolly/1238338574220546049) — coyote time, jump buffering, corner correction; developer commentary via mirror, not a formal specification.
- [Microsoft: Xbox Accessibility Guideline 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102) — contrast, configurable presentation and visual legibility; not certification.
- [Gaffer on Games: Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/) — fixed steps, interpolation and simulation/render separation.
- [Red Blob Games: A* introduction](https://www.redblobgames.com/pathfinding/a-star/introduction.html) — graph search, movement costs and related map analysis.
- [Studio research](studio-research.md) — broader publicly documented production methods. [Visual production](visual-production.md), [Animation feedback](animation-feedback.md), [Gameplay systems](gameplay-systems.md), [Worlds and AI](worlds-ai.md), [Platform and multiplayer](platform-multiplayer.md), [Quality and verification](quality-verification.md) — load a relevant module only when needed.

No engine tests, asset production, license audit of third-party assets, installation or release performed for this reference.