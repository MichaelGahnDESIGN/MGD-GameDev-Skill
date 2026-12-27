# Visual production, 2D/2.5D/3D and browser lookdev

## Workflow and quality gate

Original visual identity -> composition/reference and fixed comparison camera -> graybox/model/topology/UV -> base color and maps -> materials -> rig/animation -> light/shadows/atmosphere -> gameplay readability -> FX/particles/emission/glow -> postprocessing/color -> quality tiers -> loading/export audit. Measure budgets from first prototype; mass produce only after representative scene and real gameplay camera approval. Use local Blender/Python/Geometry Nodes or existing engine tools, modular kits, variants, material libraries, asset registry IDs, unit scale, axes, pivots, collision, LODs, animation clips and license/source notes. Keep master assets distinct from runtime exports. No reliance on new paid tools. Tests for style consistency, deformation, performance, readability, accessibility.

| Technique | Purpose and practical rule |
| --- | --- |
| 2D | Sprite atlases, layered parallax, palette, pixel snapping if needed, orthographic camera, normal-map lighting when supported; budget overdraw and animation frames. |
| 2.5D | Orthographic/controlled 3D camera or layered 2D; choose consistent depth sort, occlusion, grid/terrain and UI. Render sprite variants from own 3D models if cheaper. |
| Procedural modeling | Nodes/scripts, reusable terrain/trees/architecture; deterministic inputs, seed, intact art direction. |
| Spline modeling | Roads, rivers, rails, roots, cables; bake geometry where useful. |
| PBR | Base Color (sRGB), normal/roughness/metallic/AO maps (linear data), emissive where appropriate; UVs, tangent basis, channel packing by renderer. Validate color-space and normal-map handedness after import; preserve masters. |
| Normal maps | Simulate small shading detail, not silhouette/collision; bake high-to-low and validate tangents/swizzle. |
| Roughness/metallic/AO | Physically plausible response; AO is contact shading, not a replacement for lighting; avoid double-darkening, verify packing. |
| Materials/shaders | Reusable parameterized material library; shader variants for wind, water, wetness, magical noise, hit flash, status, dissolve; compile/prewarm only when measured, avoid variant explosion. |
| Procedural noise | Controlled material/terrain/FX variation, time/scale/seed; avoid moiré/shimmer. |
| Wind shader | Position/weight-driven vegetation movement, believable phase and gust, bounded deformation. |
| Lighting | Key/fill/rim, ambient/environment, color temperature, baked GI/lightmaps for suitable static scenes; limited realtime lights. |
| Soft shadows | Shadow budget, resolution/distance, bias and real contact; bake or approximate if native feature unsupported. |
| Depth/height fog | Distance layering, silhouettes, height fade; do not hide competitive information. |
| Volumetric light/fog | Renderer-dependent; use light-ray cards/meshes, depth fades and baked alternatives, watch transparency/overdraw. |
| Light cookies/projectors | Patterned illumination, e.g. canopy; bake masks/mesh overlays/material shaders when unsupported. |
| HDRI skies / HDR | HDRI/cubemaps for environment lighting; HDR rendering/output is separate, verify precision/display/renderer. |
| Reflections | Reflection probes/cubemaps and Fresnel; SSR/planar reflections only where supported and measured (extra passes). |
| Emission and bloom | Selective emissive material, glow and bright effects; emission is not automatic light source; maintain readable value contrast. |
| Ambient occlusion | Baked AO/contact shadows, SSAO when supported and tested; not a universal browser feature assumption. |
| Subsurface scattering | Optional skin/leaves, renderer-dependent; use material/baked approximation if needed. |
| Particle systems / VFX | Trails, sparks, fog, splashes, shockwaves, status; cap transparent overdraw, emitter counts/lifetime, use pooled/reusable emitters. |
| Postprocessing / colorgrading | Coherent tone mapping, exposure, grade, contrast, controlled motion blur/DOF, optional screen effects. Preserve UI and telegraphs. |
| Rigging / inverse kinematics | Skeletons, weights, validated rest pose, joint axes, contact/IK, weapon grips, animation layers. Runtime IK only justified; bake where possible. |
| Cloth / facial expressions | Prefer secondary bones/baked cloth or lightweight morphs; runtime cloth and complex face models optional and separately benchmarked. |
| Procedural instancing | MultiMesh/instances, batching, material reuse, spatially grouped culling, LOD/HLOD, impostors where appropriate. |

## Modular characters and stylized rendering

For six-view neutral references, separated bodies, sculpted hair clumps, fur tufts/cards, garments and capes, toon materials, bone-based secondary motion, procedural builder proposals and skin compatibility, use [Modular character production](modular-character-production.md). Actual renderer, asset QA and gameplay camera remain authoritative.

## Browser and rendering tiers

Verify actual engine/export/renderer version before feature selection. Godot 4 browser baseline: Compatibility/WebGL 2 according to current stable documentation; no automatic Forward+/native volumetric fog, SSR, light projectors or native SSS assumption. Verify SSAO, glow, lightmap bake availability and screen buffers on actual version and Web device. Approximate unsupported effects or omit. Three.js WebGPURenderer/TSL with WebGL 2 fallback is an optional engine/preview candidate for a concrete task, validate fallback separately; no engine migration by default. See [Godot renderers](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html), [Godot Web-export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html), [Three.js](https://threejs.org/manual/pages/webgpurenderer).

Set Low/Medium/High/Ultra or existing tiers. Scale render resolution, shadows, vegetation, particles, LOD distances, optional reflections/AO/glow/fog; game rules and essential cues remain identical. Establish target-device/browser matrix including Safari if target. Profile CPU/GPU, frame-time percentiles, memory, draw calls, triangles, texture VRAM where available, load/start/transition, overdraw and compilation stalls. Use fixed resolution/camera/scene comparisons; no arbitrary FPS claims. Avoid optimization before evidence, but establish budgets early. Frustum/occlusion culling (where beneficial), spatial instancing, batching, atlases, compressed textures/meshes, LODs, chunking/loading, prewarm measured hitches, remove unused assets, immutable versioned caches, reduced startup scene. Use on-demand downloads and loading progress, correct MIME/cache headers and actual target tests. No hidden resource waste or fairness advantage from graphics settings.

## Free production choices

Blender and its native tools, engine shader editors, Krita/GIMP/Audacity if already installed or verified free and useful; local scripts and own rights-cleared artwork. [Poly Haven](https://polyhaven.com/license) advertises its downloadable HDRIs, textures and models under CC0; use individual free downloads only and record provenance, not paid add-ons or subscriptions. No new paid marketplace packs, generators, API credits, cloud renderers or services; free asset licenses individually check (including attribution, commercial use, redistribution and derivative asset conditions). Do not promise commercial rights for generated or third-party assets without review. Optional advanced model/face/tool only if locally feasible at zero additional cost, dependencies/license/weights audited, or existing resource approved; no required AI vendor.