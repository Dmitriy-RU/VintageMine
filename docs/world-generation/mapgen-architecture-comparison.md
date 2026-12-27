# Mapgen Architecture Comparison

**Status:** Initial source-code review  
**Scope:** Luanti built-in map generators V7 and Valleys as present in VintageMine  
**Purpose:** Record evidence-based architectural findings and guide further investigation. This is not a final generator design.

## 1. Current conclusions

- V7 and Valleys share Luanti's map-generation infrastructure, but implement terrain formation independently.
- V7 constructs a base height field and adds several terrain features through separate masks/fields.
- Valleys uses a more explicitly valley-oriented terrain model: river-distance field, valley depth, valley profile, base elevation, and a 3D fill field.
- Valleys' river placement is still procedural noise-based. It does not calculate drainage basins, flow accumulation, or a connected river network from terrain.
- Valleys has a hard dependency on `BiomeGenOriginal`. This is a real extensibility constraint, not merely a visual difference.
- Neither generator currently represents a world as a hierarchy of geographic regions with explicit landforms, watersheds, or geological provinces.
- No conclusion is made yet that one generator has a generally superior architecture. The current review covers only the terrain-generation path and immediate dependencies.

## 2. Shared execution architecture

Both generators derive from `MapgenBasic` and implement their own `makeChunk()` and `generateTerrain()` methods.

The common chunk pipeline includes:
1. Establish chunk and overgeneration bounds.
2. Generate base terrain.
3. Update the heightmap.
4. Generate biome-specific surface materials.
5. Generate caves/caverns.
6. Place ores and dungeons.
7. Place decorations.
8. Update liquids and calculate lighting.

The broad pipeline is therefore shared. Differences in terrain architecture are concentrated in each generator's terrain model and in how that model interacts with biome data.

Relevant source:
- `src/mapgen/mapgen.cpp` — `MapgenBasic`, shared terrain-adjacent operations.
- `src/mapgen/mapgen_v7.cpp` — V7 chunk pipeline.
- `src/mapgen/mapgen_valleys.cpp` — Valleys chunk pipeline.

## 3. V7 terrain model

### 3.1 Base terrain

V7 calculates four 2D noise fields:
- `terrain_persist` — controls persistence used by the base and alternate height noises.
- `terrain_base` — one candidate terrain height.
- `terrain_alt` — alternate candidate terrain height.
- `height_select` — blends the two candidates.

The resulting base height is selected/blended by `baseTerrainLevelFromMap()`. If the alternate height exceeds the base height, it is selected directly; otherwise the selector blends the two.

### 3.2 Additional terrain features

Features are layered into the voxel volume separately:
- Mountains use a 2D mountain-height field and a 3D mountain-density field.
- River channels use a 2D underwater-ridge field and a 3D ridge field. The channel test is evaluated in the vertical voxel loop.
- Optional floatlands use a separate 3D noise field and vertical tapering.

This is a compositional architecture: a base surface plus independently evaluated terrain masks/features. It offers clear feature-level controls, but the relationships between those features are mostly encoded by formulas and thresholds rather than by a shared geographic model.

### 3.3 Biome interaction

V7 generates terrain first, then calculates biome noise and generates biome materials. Its terrain-generation method does not directly adjust the biome heat/humidity maps as part of constructing the terrain.

Relevant source:
- `src/mapgen/mapgen_v7.h` — parameters and noise-field inventory.
- `src/mapgen/mapgen_v7.cpp` — `baseTerrainLevelAtPoint()`, `getMountainTerrainFromMap()`, `getRiverChannelFromMap()`, `generateTerrain()`, `makeChunk()`.

## 4. Valleys terrain model

### 4.1 Valley surface

Valleys calculates 2D fields for:
- inter-valley slope;
- river location;
- base terrain height;
- valley depth;
- valley profile.

For each horizontal position, it derives:
- a base level representing river-bank elevation;
- distance from the river boundary;
- valley height as a function of distance and valley profile;
- an approximate surface elevation;
- a slope/amplitude term used by the 3D fill field.

The valley cross-section is therefore an explicit part of the terrain formula, rather than an independent river cut applied to a separately generated base terrain.

### 4.2 Rivers

River locations are determined by the threshold applied to the absolute value of the 2D river noise field. The river cross-section is shaped using a circular profile and a configurable depth.

This produces downhill-looking rivers because their elevation follows the local base terrain. However, the algorithm does not derive river paths from watershed topology or calculate water flow across the terrain. The river field itself remains noise-defined.

### 4.3 3D terrain fill

A 3D noise field (`inter_valley_fill`) is combined with the slope term and vertical distance from the estimated surface. Positive density produces solid terrain.

This gives Valleys a useful separation between:
- the large-scale valley cross-section in 2D;
- local terrain shape/roughness and volume in 3D.

### 4.4 Biome interaction and coupling

Valleys calculates biome noise before terrain generation. This ordering is required because the terrain pass reads and modifies the biome generator's heat and humidity maps:
- altitude chill can reduce heat with elevation;
- altitude dry can reduce humidity with elevation;
- humid rivers can alter humidity near river valleys;
- variable river depth can depend on heat and humidity.

The implementation explicitly checks that the biome generator is `BIOMEGEN_ORIGINAL` and stores it as `BiomeGenOriginal*`. This is a hard dependency and makes the terrain generator less independent from the current biome implementation.

Relevant source:
- `src/mapgen/mapgen_valleys.h` — parameter and field inventory, explicit `BiomeGenOriginal*` dependency.
- `src/mapgen/mapgen_valleys.cpp` — constructor, `getSpawnLevelAtPoint()`, `generateTerrain()`, `makeChunk()`.

## 5. Initial architectural comparison

| Aspect | V7 | Valleys |
|---|---|---|
| Shared infrastructure | `MapgenBasic` | `MapgenBasic` |
| Large-scale surface | Blended base/alternate height fields | Explicit valley profile around noise-defined rivers |
| Mountains / slopes | Separate mountain density overlay | Valley depth and slope amplitude |
| 3D terrain | Mountain/ridge/floatland feature fields | Inter-valley fill field |
| Rivers | Separate channel mask; constrained around water level | Noise-defined river corridors following local base elevation |
| Hydrology | No watershed/flow simulation found in terrain path | No watershed/flow simulation found in terrain path |
| Climate coupling | Terrain pass does not directly modify biome heat/humidity | Terrain pass directly adjusts biome heat/humidity |
| Biome implementation coupling | No equivalent hard dependency found in V7 terrain path | Hard dependency on `BiomeGenOriginal` |
| Feature composition | More visibly separated overlays | More integrated valley cross-section formula |
| Geographic region model | Not present in reviewed code | Not present in reviewed code |

## 6. What these findings do and do not mean

### Supported findings

- V7 is organized around a base height model with separately layered terrain features.
- Valleys is organized around a valley/riverside cross-section, with 3D fill controlling the volume and irregularity of terrain.
- Valleys integrates some altitude and river effects into the existing biome heat/humidity maps.
- Valleys is more tightly coupled to the current biome generator.
- Neither reviewed terrain algorithm is a hydrological watershed simulation.

### Not established yet

- Which implementation is easier to extend overall.
- Which one is more efficient under representative world-generation workloads.
- Whether either implementation has chunk-boundary or generation-order defects.
- Whether their cave, ore, decoration, and biome pipelines differ in important ways beyond the shared `MapgenBasic` infrastructure.
- Whether the current Valleys visual result comes primarily from its terrain model, its default noise parameters, or their interaction with Minetest Game content.
- Whether either implementation is a suitable foundation for VintageMine.

## 7. Next investigation plan

1. **Parameter model and tuning surface**
   - Compare all default noise parameters and exposed settings.
   - Identify which parameters control macro-scale geography versus local detail.
   - Determine whether the apparent quality gap is primarily algorithmic or parameter-driven.

2. **Biome architecture**
   - Trace `BiomeGenOriginal`: climate noise, biome selection, vertical transitions, and how mapgen-specific terrain modifies climate.
   - Identify the actual extension points and coupling costs.

3. **Chunk determinism and boundaries**
   - Trace seed derivation, overgeneration, noise-map bounds, heightmap use, and cross-chunk consistency.
   - Check whether either terrain model relies on data outside the generated chunk and how this is made deterministic.

4. **Subsurface generation**
   - Compare cave/cavern invocation and parameters, then trace ore and decoration placement.
   - Separate shared infrastructure from generator-specific behavior.

5. **Architecture options for VintageMine**
   - Only after the above, define requirements for a possible regional/landform model.
   - Keep the current decision open: reuse Valleys, adapt parts of it, or build a new terrain model over Luanti's infrastructure.

## 8. Decision log

- **D-001 — No winner by visual impression:** Valleys' more acceptable visual style does not establish architectural superiority.
- **D-002 — Preserve the distinction between terrain and world simulation:** Noise-based terrain composition is not inherently a defect. The review must identify concrete coupling, extensibility, determinism, or modeling limitations.
- **D-003 — No implementation commitment yet:** Do not replace V7/Valleys or begin a custom generator until the comparison and gameplay observations justify it.

## 9. Source files reviewed

VintageMine repository, `master`:
- `src/mapgen/mapgen.cpp`
- `src/mapgen/mapgen_v7.h`
- `src/mapgen/mapgen_v7.cpp`
- `src/mapgen/mapgen_valleys.h`
- `src/mapgen/mapgen_valleys.cpp`
- `src/mapgen/mg_biome.h`
- `src/mapgen/mg_biome.cpp`

The review is based on the source currently present in VintageMine. Upstream documentation may help explain intended behavior, but source code is the primary evidence for implementation claims.


## 10. Parameter scales and climate/biome model (second review stage)

### 10.1 Default terrain-noise scales

The defaults are defined in the parameter constructors, not in `defaultsettings.cpp`. The values below are source defaults; world settings can override them.

| Generator / field | Default spatial scale (X,Y,Z) | Octaves | Role |
|---|---:|---:|---|
| V7 `terrain_base` | 600,600,600 | 5 | Base height candidate |
| V7 `terrain_alt` | 600,600,600 | 5 | Alternate height candidate |
| V7 `terrain_persist` | 2000,2000,2000 | 3 | Modulates persistence of both height candidates |
| V7 `height_select` | 500,500,500 | 6 | Selects/blends height candidates |
| V7 `mount_height` | 1000,1000,1000 | 3 | Large-scale mountain height |
| V7 `mountain` | 250,350,250 | 5 | 3D mountain body |
| V7 `ridge_uwater` | 1000,1000,1000 | 5 | Large-scale river/ridge placement |
| V7 `ridge` | 100,100,100 | 4 | 3D river-channel shape |
| Valleys `terrain_height` | 1024,1024,1024 | 6 | Base elevation / river-bank level |
| Valleys `valley_depth` | 512,512,512 | 1 | Valley depth |
| Valleys `valley_profile` | 512,512,512 | 1 | Valley cross-section profile |
| Valleys `rivers` | 256,256,256 | 5 | River corridor field |
| Valleys `inter_valley_slope` | 128,128,128 | 1 | Slope amplitude between valleys |
| Valleys `inter_valley_fill` | 256,512,256 | 6 | 3D terrain fill / local variation |

These values should not be read as a direct quality ranking. The fields have different mathematical roles and amplitudes. A 256-node river-field scale in Valleys is not equivalent to a 1000-node V7 underwater-ridge scale: the thresholding and subsequent geometry differ.

The defaults nevertheless expose a useful distinction:
- V7 spreads terrain formation across a base-height selector and separate mountain/ridge feature fields, with several broad and medium scales.
- Valleys assigns explicit scales to the river corridors, valley depth/profile, inter-valley slope, and 3D fill. This makes its conceptual controls easier to map to recognizable terrain properties.

### 10.2 Climate noise is a separate, coarse field

`BiomeGenOriginal` uses four 2D noise fields:
- heat: scale 1000 × 1000, 3 octaves;
- humidity: scale 1000 × 1000, 3 octaves;
- heat blend: scale 8 × 8, 2 octaves;
- humidity blend: scale 8 × 8, 2 octaves.

The blend fields are added to the main heat/humidity fields. The resulting heat and humidity values are used to choose the closest registered biome in climate space, subject to that biome's vertical limits and optional vertical blend.

This means the stock biome system already has:
- broad climate variation;
- small-scale climate perturbation;
- biome-specific altitude ranges.

It does not, by itself, derive climate from a coherent atmospheric or hydrological simulation.

### 10.3 What Valleys adds

Valleys applies optional terrain-derived adjustments to the same heat/humidity arrays before biome selection:
- altitude chill lowers heat with elevation;
- altitude dry lowers humidity with elevation;
- humid rivers adjust humidity near river corridors;
- variable river depth uses heat and humidity.

The default feature flags enable altitude chill, humid rivers, variable river depth, and altitude dry. The altitude adjustment scale defaults to 90 nodes.

This is a genuine integration of terrain and climate, but it is implemented as mapgen-specific mutation of the biome generator's intermediate arrays. It is not a general climate API shared by all mapgens.

### 10.4 V7 comparison

V7 calculates its terrain before calling `calcBiomeNoise()` and `generateBiomes()`. Its terrain pass does not make equivalent altitude/river adjustments to heat and humidity.

This is a limitation of V7's current integration, but not proof that its terrain algorithm is intrinsically incapable of supporting terrain-aware climate. The missing capability is primarily an integration/API issue: the current V7 pipeline does not feed terrain-derived climate modifiers into biome calculation.

### 10.5 Biome architecture implications

The biome implementation itself is not a rich ecological model:
- climate is represented by two scalar fields (heat and humidity);
- biome selection finds the closest registered biome in that two-dimensional climate space;
- vertical limits and vertical blending are additional constraints;
- surface materials and decoration are applied later by the mapgen pipeline.

Valleys improves selected terrain/climate interactions, but its direct dependency on `BiomeGenOriginal` is a poor pattern to reproduce. A more extensible design would expose explicit terrain/climate inputs or modifiers through an interface, rather than allowing a mapgen to cast to a concrete biome implementation and mutate its internal buffers.

## 11. Updated findings

### Supported conclusions after stage 2

- Default noise scales reveal deliberate differences in model structure, but cannot be compared as if fields with different roles were interchangeable.
- Valleys exposes terrain concepts (river corridors, valley depth/profile, inter-valley slope) more directly in its parameter model.
- V7 uses a base-height selector plus separate terrain-feature fields. Its model is more compositional, but the semantic relationships between fields are less explicit.
- The stock biome model uses broad heat/humidity fields plus fine-scale blend noise and vertical biome limits.
- Valleys adds altitude- and river-aware climate adjustments, but does so through a concrete dependency on `BiomeGenOriginal`.
- V7 lacks those particular terrain-to-climate adjustments in its current pipeline; this should be treated as an integration gap, not as a fundamental mathematical limitation of V7.

### Decision log additions

- **D-004 — Do not compare noise scales without their roles:** Frequency/scale values only make sense in the context of each field's formula and amplitude.
- **D-005 — Keep climate coupling abstract:** VintageMine should not copy Valleys' direct cast and mutation of a concrete biome generator. If terrain-aware climate is required, define a stable data flow/interface for terrain-derived modifiers.
- **D-006 — Separate climate from biome classification:** Heat/humidity are climate inputs; selecting a biome from them and applying vertical constraints is a separate operation. Preserve this distinction in future design.

## 12. Next investigation plan (updated)

1. **Chunk determinism and boundaries**
   - Trace seed derivation, overgeneration, noise-map bounds, heightmap use, and cross-chunk consistency.
   - Check whether either terrain model relies on data outside the generated chunk and how this is made deterministic.
2. **Subsurface generation**
   - Compare cave/cavern invocation and parameters, then trace ore and decoration placement.
   - Separate shared infrastructure from generator-specific behavior.
3. **Extension and performance implications**
   - Identify allocations, noise-map evaluations, per-node/per-column work, and feature-flag costs.
   - Establish which parts can be reused without inheriting concrete implementation coupling.
4. **Architecture options for VintageMine**
   - Only after the above, define requirements for a possible regional/landform model.
   - Keep the current decision open: reuse Valleys, adapt parts of it, or build a new terrain model over Luanti's infrastructure.


## 13. Chunk determinism and boundary behavior (third review stage)

### 13.1 Coordinate-based noise sampling

Both V7 and Valleys pass absolute world-space node coordinates (`node_min.X/Y/Z`) into `Noise::noiseMap2D/3D`. The noise implementation:
- divides the supplied world coordinate by the configured spread;
- derives the integer lattice origin with `floor()`;
- evaluates lattice noise using the world lattice coordinates and a fixed seed;
- interpolates values for each requested sample.

The generated value at a world coordinate therefore does not depend on which chunk requested it. Adjacent chunks sample the same underlying continuous noise field, provided they use the same world seed and noise parameters.

This is a strong foundation for chunk-order-independent terrain generation. It is not, by itself, proof that every later operation is seam-free.

### 13.2 Seed model

The base map seed is truncated to a signed 32-bit value in `Mapgen::Mapgen()` for compatibility with existing worlds. Both mapgens use this seed for terrain noise.

A separate chunk-specific seed is calculated using `getBlockSeed2()` from `full_node_min` and the map seed. It is used by chunk-level randomized operations such as ore/decor placement and cave/dungeon routines.

The seed model is deterministic, but the 32-bit truncation is an inherited compatibility constraint. VintageMine should not silently change it if existing-world compatibility is ever required.

### 13.3 Chunk bounds and overgeneration

Both mapgens use the same bounds setup in `makeChunk()`:
- `node_min/node_max` define the requested generation bounds;
- `full_node_min/full_node_max` extend the working region by one MapBlock around the requested area;
- 3D terrain noise buffers are allocated with vertical overgeneration (one node above and below in the relevant terrain fields);
- liquids and lighting use the larger working bounds.

V7 and Valleys both calculate terrain over the same requested node bounds and use the same general overgeneration scheme. No mapgen-specific difference in horizontal terrain boundary handling was found in the reviewed paths.

### 13.4 Important distinction: deterministic noise versus deterministic post-processing

The terrain noise itself is coordinate-based and reproducible. Other stages are separate algorithms:
- ores and decorations use chunk-specific seeds and manager placement rules;
- random-walk caves and dungeons use pseudorandom generators;
- liquid updates and lighting operate on the extended voxel area;
- biome generation uses per-chunk intermediate arrays.

These stages need separate tests for order independence and seam behavior. The source review alone does not establish that all post-processing is invariant to chunk request order or to different emerge-region sizes.

### 13.5 Biome generator concurrency warning

`BiomeGen` is explicitly documented in `mg_biome.h` as not thread-safe. It owns mutable per-chunk intermediate state (`m_pmin`, heat/humidity noise results, and biome map buffers).

This is not a V7-versus-Valleys difference: both rely on the shared biome infrastructure. Valleys adds another concern by directly mutating the concrete `BiomeGenOriginal` heat/humidity buffers. The actual safety model depends on how emerge workers own/clone biome-generator instances; this must be traced before making any concurrency claim.

## 14. Updated findings after stage 3

### Supported conclusions

- V7 and Valleys share the same coordinate-based noise implementation and chunk-bound setup.
- Their core terrain noise fields are sampled from absolute world coordinates, supporting deterministic values across chunk boundaries.
- Both use the same map-seed truncation and chunk-seed helper inherited from the common mapgen infrastructure.
- No fundamental chunk-boundary disadvantage of one terrain algorithm over the other has been established.
- The explicit non-thread-safe warning belongs to the shared biome generator; Valleys' concrete access to its mutable arrays makes the coupling more visible, but does not by itself prove a race in the current worker architecture.

### Still requiring validation

- Emerge-worker ownership and cloning of biome-generator instances.
- Whether ore/deco/cave/dungeon operations are fully independent of generation-region grouping and order.
- Seam behavior of biome surfaces, caves, liquids, and lighting under adjacent chunks generated in different orders.
- Performance cost of each mapgen at equal chunk size and comparable world settings.

### Decision log additions

- **D-007 — Preserve absolute-coordinate procedural fields:** Any VintageMine terrain field should be a pure function of world coordinates, world seed, and immutable parameters. Chunk generation must not depend on visitation order.
- **D-008 — Treat post-processing separately:** Deterministic noise does not guarantee deterministic caves, decorations, liquids, lighting, or biome state. Each stage needs its own boundary/order tests.
- **D-009 — Do not infer thread safety from deterministic noise:** Mutable biome buffers and worker ownership require a separate concurrency review.

## 15. Next investigation plan (updated)

1. **Worker ownership and concurrency**
   - Trace emerge-thread/mapgen/biome-generator construction and cloning.
   - Establish which state is per worker, per mapgen, or shared.
2. **Subsurface generation**
   - Compare cave/cavern invocation and parameters, then trace ore and decoration placement.
   - Separate shared infrastructure from generator-specific behavior.
3. **Performance implications**
   - Count noise fields, sample volumes, per-column/per-node work, allocations, and feature-flag costs.
   - Compare representative workloads rather than field count alone.
4. **Architecture options for VintageMine**
   - Only after the above, define requirements for a possible regional/landform model.
   - Keep the current decision open: reuse Valleys, adapt parts of it, or build a new terrain model over Luanti's infrastructure.


## 16. Emerge-worker ownership and biome concurrency (fourth review stage)

The previous section identified the non-thread-safe warning on `BiomeGen` and left worker ownership open. The emerge implementation resolves this point.

### 16.1 One mapgen instance per emerge worker

`EmergeManager::initMapgens()` creates one `Mapgen` instance for every emerge thread. Each mapgen receives its own `EmergeParams`.

The `EmergeParams` constructor clones:
- the biome manager;
- the ore manager;
- the decoration manager;
- the schematic manager;
- the biome generator, bound to that cloned biome manager.

The worker selects `m_mapgens[id]` and uses that mapgen instance for its `makeChunk()` calls. Therefore, the mutable `BiomeGenOriginal` buffers are not shared between mapgen workers in this architecture.

Valleys' direct mutation of `heatmap` and `humidmap` is consequently worker-local in the current emerge setup. The direct dependency remains an extensibility and abstraction problem, but the inspected ownership model does not indicate a cross-worker data race from this mutation.

### 16.2 Default threading policy

The current emerge code enables automatic multithreading by default only for `MAPGEN_SINGLENODE`. Other mapgens, including V7 and Valleys, default to one emerge thread unless `num_emerge_threads` is explicitly set.

If multiple threads are explicitly configured, each receives its own mapgen and cloned `EmergeParams` state as described above.

The source comment links this conservative policy to an unfinished-slice issue in map generation. It is a shared infrastructure limitation, not a difference between V7 and Valleys.

### 16.3 Updated concurrency conclusion

- The shared biome generator class is documented as not thread-safe because it contains mutable intermediate state.
- The current worker architecture isolates that state by cloning one biome generator per mapgen worker.
- Valleys mutates its worker-local biome arrays; this is not evidence of a race in the current ownership model.
- The remaining architectural concern is coupling: Valleys assumes the concrete `BiomeGenOriginal` representation rather than using a general terrain-to-climate interface.

### Decision log addition

- **D-010 — Keep mutable generation state worker-local:** A VintageMine generator should own its scratch buffers per worker/job or use immutable shared inputs. Do not share mutable climate/biome work buffers between concurrent chunk jobs.

## 17. Next investigation plan (updated)

1. **Subsurface and feature pipeline**
   - Compare cave/cavern parameter defaults and invocation details.
   - Trace ore, dungeon, and decoration placement to distinguish shared behavior from generator-specific behavior.
2. **Performance implications**
   - Compare field allocations and sample counts at representative chunk sizes.
   - Identify avoidable work, especially per-node/per-column loops and repeated noise evaluation.
3. **Architecture options for VintageMine**
   - Consolidate the requirements for regional/landform generation only after the remaining implementation review.
   - Keep the current decision open: reuse Valleys, adapt parts of it, or build a new terrain model over Luanti's infrastructure.


## 18. Subsurface and post-terrain pipeline (fifth review stage)

### 18.1 Shared cave algorithms

Both generators inherit the same `MapgenBasic` cave operations:
- noise-intersection tunnels use the same `CavesNoiseIntersection` implementation and the generator's `np_cave1`, `np_cave2`, and `cave_width`;
- caverns use the same `CavernsNoise` implementation with generator-specific cavern noise and parameters;
- random-walk caves use the same `CavesRandomWalk` implementation and the generator's cave-count/depth/flooding settings.

The default `np_cave1` and `np_cave2` values are identical between V7 and Valleys. The common cave width and random-walk defaults are also identical.

### 18.2 Cavern differences

| Parameter | V7 | Valleys |
|---|---:|---:|
| Cavern noise scale | 384 × 128 × 384 | 768 × 256 × 768 |
| Octaves | 5 | 6 |
| Cavern limit | -256 | -256 |
| Cavern taper | 256 | 192 |
| Cavern threshold | 0.7 | 0.6 |
| Cavern enable switch | Dedicated `caverns` mapgen flag | No dedicated Valleys flag |

V7's default `caverns` flag is enabled, but can be disabled independently while retaining the other cave stages. Valleys invokes cavern generation whenever the shared `MG_CAVES` flag is enabled; it has no separate cavern toggle.

The cavern fields are therefore tuned differently, but the algorithm and infrastructure are shared. This is a parameter/model choice rather than a wholly separate underground architecture.

### 18.3 Cave ordering and large-cave suppression

Both mapgens:
1. Generate noise-intersection tunnels.
2. Generate caverns.
3. Generate random-walk caves.

Both suppress large random-walk caves in a chunk where a cavern was detected, to avoid excessive liquid and floating overgenerated liquid. This is the same shared strategy.

### 18.4 Dungeon defaults differ

Both use the shared `MapgenBasic::generateDungeons()` implementation, but the default vertical range differs:
- V7: `dungeon_ymin = -31000`, `dungeon_ymax = 31000`;
- Valleys: `dungeon_ymin = -31000`, `dungeon_ymax = 63`.

This is a material default behavior difference. It should not be attributed to the terrain architecture: it is a generator parameter choice that affects where the shared dungeon system is allowed to run.

### 18.5 Ores and decorations

Both generators invoke the same registered ore and decoration managers over the same requested node bounds, using the chunk seed. The manager instances are cloned per emerge worker.

The actual distribution is defined by registered ore/decor definitions and their placement algorithms, not by a distinct V7 or Valleys implementation. Differences in the generated result may still arise indirectly from the different terrain, biome map, and node availability.

### 18.6 Shared versus generator-specific responsibilities

| Stage | Implementation |
|---|---|
| Terrain shape | Generator-specific |
| Heightmap update | Shared `Mapgen` infrastructure |
| Biome surface/filler/riverbed placement | Shared `MapgenBasic` |
| Noise-intersection caves | Shared `MapgenBasic` / cave implementation |
| Caverns | Shared algorithm, generator-specific parameters and enable policy |
| Random-walk caves | Shared `MapgenBasic` |
| Ores | Shared manager |
| Dungeons | Shared algorithm, generator-specific vertical defaults |
| Decorations | Shared manager |
| Liquid update and lighting | Shared `Mapgen` infrastructure |

## 19. Updated findings after stage 5

### Supported conclusions

- The underground pipeline is substantially shared; V7 and Valleys do not represent two fundamentally different cave architectures.
- Their default cave tunnel and random-walk settings are mostly identical.
- Cavern behavior differs through noise scale, octave count, taper, threshold, and enable policy.
- Valleys lacks an independent cavern toggle; V7 can disable caverns separately from other caves.
- Dungeon vertical range differs significantly by default, despite using the same implementation.
- Ore/decor placement, biome surface application, liquids, and lighting are shared infrastructure.

### Decision log addition

- **D-011 — Prefer reusable subsystem implementations:** VintageMine should keep cave algorithms, ore/decor placement, and surface-material application separate from the terrain model. Terrain generators should provide the required geometry/biome context rather than duplicate these systems.
- **D-012 — Separate algorithm from defaults:** Differences in cavern and dungeon behavior should be recorded as parameter/policy differences unless the underlying implementation actually differs.

## 20. Next investigation plan (updated)

1. **Performance and cost model**
   - Compare noise-field allocations, 2D/3D sample volumes, and per-node/per-column work.
   - Identify expensive work that is unconditional or repeated.
2. **Remaining extension points**
   - Review mapgen registration/parameter ownership and how a new generator can reuse shared subsystems.
   - Identify the minimal coupling points that would need refactoring for a VintageMine-specific generator.
3. **Architecture synthesis**
   - Convert findings into requirements and explicit non-goals for VintageMine's future world-generation architecture.
   - Do not select or implement a new generator until the comparison is complete.


## 21. Static performance and work model (sixth review stage)

This section estimates algorithmic work from the source. It is not a benchmark and does not establish wall-clock performance.

### 21.1 Noise-map work

For a fixed chunk size, `Noise::noiseMap2D/3D()` fills an output array and performs interpolation for every output sample on every octave. A first-order estimate is therefore:

- 2D field cost is proportional to `chunk_X × chunk_Z × octave_count`;
- 3D field cost is proportional to `chunk_X × (chunk_Y + overgeneration) × chunk_Z × octave_count`.

3D fields are materially more expensive because their output volume includes the vertical dimension.

### 21.2 Terrain-field octave inventory

With default feature flags and in a chunk where V7 river generation is active:

| Work category | V7 | Valleys |
|---|---:|---:|
| Core 2D terrain fields | 4 fields / 19 octaves | 5 fields / 14 octaves |
| Additional 2D terrain fields | mountain height + river placement / 8 octaves | included above |
| 3D terrain fields | mountain + river / 9 octaves | inter-valley fill / 6 octaves |
| Total terrain 2D octave passes | about 27 | 14 |
| Total terrain 3D octave passes | about 9 | 6 |

V7's river fields are conditional: the 2D underwater-ridge and 3D ridge fields are calculated only for chunks near the water level and when floatlands are not being generated. Mountain fields are conditional on the mountains flag. Valleys calculates all five 2D fields and its 3D fill field on every terrain-generation call.

The table excludes common biome climate fields, filler-depth noise, caves, ores, decorations, liquids, and lighting.

### 21.3 Interpretation

- V7 performs more terrain-noise octave passes in the default configuration, particularly in 3D when both mountains and rivers are active.
- Valleys has fewer noise passes, but performs more involved per-column calculations: exponential valley profile evaluation, river-bed shaping, and optional climate adjustments.
- Both generators perform a vertical voxel loop to write terrain nodes.
- Valleys' 3D fill field is always generated; V7's 3D feature fields depend on enabled features and vertical chunk location.
- The raw octave inventory is a useful profiling hypothesis, not a reliable speed ranking. Cache behavior, noise spread, chunk dimensions, branch behavior, and post-processing can change the result.

### 21.4 Allocation and reuse

Each mapgen constructs and retains its `Noise` objects and result buffers. The terrain methods refill those buffers for each chunk rather than creating a new `Noise` object per sample. Both generators follow this pattern.

The worker-local `Mapgen` and `EmergeParams` ownership means each worker has its own noise and biome scratch state. Increasing emerge thread count therefore increases the number of such working sets.

### 21.5 Profiling required

A meaningful comparison should use:
- the same build configuration and machine;
- the same map seed and chunk dimensions;
- the same biome/ore/decoration content;
- equal generated chunk regions, including surface, high-altitude, and underground chunks;
- warm-up runs and repeated measurements;
- separate timings for terrain noise, voxel fill, caves, ores/decorations, liquid updates, and lighting.

A single total generation time would hide whether a difference comes from the terrain algorithm or shared post-processing.

## 22. Updated findings after stage 6

### Supported conclusions

- V7 has a larger default terrain-noise octave inventory than Valleys when its default mountain/ridge features are active.
- V7's 3D feature-field work is conditional; Valleys always evaluates its 3D fill field.
- Valleys reduces noise-field count but has more complex per-column valley and river calculations.
- Static source inspection cannot establish which generator is faster in practice.

### Decision log addition

- **D-013 — Benchmark by pipeline stage:** Do not infer performance from source complexity or noise-field count alone. Measure terrain, subsurface, decoration, liquid, and lighting costs separately.

## 23. Next investigation plan (updated)

1. **Extension points and ownership**
   - Review mapgen registration, parameter construction, biome selection, and Lua-facing hooks.
   - Identify the minimal coupling points that would need refactoring for a VintageMine-specific generator.
2. **Architecture synthesis**
   - Consolidate evidence into requirements and non-goals for a future VintageMine world-generation architecture.
   - Decide whether an actual performance benchmark is warranted after the intended gameplay and world scale are clearer.


## 24. Extension points and integration cost (seventh review stage)

### 24.1 Built-in mapgen registration is static

Built-in mapgens are registered through a compile-time descriptor array and two factory switches:
- name-to-enum mapping is based on the order of `g_reg_mapgens` and `MapgenType`;
- `createMapgen()` constructs the implementation;
- `createMapgenParams()` constructs the matching parameter class.

Adding a new native C++ mapgen therefore requires coordinated edits to the enum, descriptor array, mapgen factory, parameter factory, and the build system/source list. This is straightforward but not a dynamic plugin registration architecture.

### 24.2 MapgenBasic is the intended reuse layer

The source explicitly describes `MapgenBasic` as a reusable base for conventional generators. It provides:
- biome surface/filler/riverbed placement;
- top dust placement;
- noise-intersection caves;
- random-walk caves;
- caverns;
- dungeons.

A subclass supplies its own terrain-generation implementation and controls the order in which the shared operations run. Both V7 and Valleys follow this intended architecture.

This is a sound separation of terrain skeleton generation from common world-content passes. The main weakness is not the existence of `MapgenBasic`, but that some shared systems still assume the current biome representation.

### 24.3 Biome implementation is not dynamically extensible

The abstract `BiomeGen` interface provides the operations needed by mapgens, and V7 mostly uses that interface. However:
- the only registered biome generator type is `BIOMEGEN_ORIGINAL`;
- `BiomeManager::createBiomeGen()` only constructs `BiomeGenOriginal`;
- `MapgenParams::readParams()` creates the Original biome parameters directly;
- Lua mapgen APIs expose heat/humidity buffers only when the implementation is Original.

Valleys goes further and stores a concrete `BiomeGenOriginal*`, failing initialization if another implementation is supplied.

This means the abstract interface exists, but the complete engine path is not yet a general biome-generator plugin system.

### 24.4 Lua extensibility is content/post-processing oriented

The Lua mapgen API supports registration and configuration of:
- biomes;
- ores;
- decorations;
- schematics;
- mapgen settings and noise parameters;
- mapgen-thread access to objects such as the VoxelManip, heightmap, biomemap, and generation notifications.

This is useful for extending world content and modifying generated chunks. It does not provide a general Lua API for registering a new native terrain-generation algorithm in the built-in mapgen registry.

### 24.5 Relative extension characteristics

| Concern | V7 | Valleys |
|---|---|---|
| Uses shared `MapgenBasic` | Yes | Yes |
| Implements own terrain model | Yes | Yes |
| Uses abstract biome interface for core mapgen work | Yes | No, concrete Original dependency for terrain/climate coupling |
| Can run against another `BiomeGen` implementation in principle | Closer to possible; still constrained by engine factories and Lua API | Explicitly rejected |
| Native registration | Static engine registry | Static engine registry |
| Lua content extension | Shared Lua mapgen API | Shared Lua mapgen API |

V7 is architecturally less coupled to the concrete biome implementation. This is a real advantage in extensibility, independent of its visual result.

## 25. Implications for VintageMine

The comparison now supports several preliminary design requirements. These are constraints for future design, not an implementation proposal.

1. **Keep terrain generation replaceable.** A terrain model should produce a terrain skeleton and surface/height data without owning unrelated ore, decoration, cave, liquid, or lighting systems.
2. **Use explicit data contracts between terrain and climate.** Terrain-derived elevation, water proximity, slope, and exposure should be supplied as data/modifiers. A terrain generator should not cast to a concrete climate implementation and mutate its private buffers.
3. **Make world fields pure and coordinate-based.** Terrain, climate, and geology fields should be reproducible from world seed, world coordinates, and immutable parameters.
4. **Separate climate fields from biome classification.** Climate describes environmental conditions; biome selection maps climate plus elevation/other constraints to a biome; surface materials and ecology are later stages.
5. **Keep shared content passes independent.** Caves, ore placement, decorations, and surface materials should be reusable with different terrain models.
6. **Avoid a monolithic mapgen class.** Large-scale landforms, local terrain detail, hydrology, climate, geology, and surface ecology should have explicit responsibilities and stable interfaces.
7. **Do not assume the stock biome system is the final model.** Its two-dimensional heat/humidity nearest-biome classifier is a useful baseline, not a complete climate/ecology simulation.

### Current architectural assessment

- **V7:** less coupled to the concrete biome generator and uses a clear shared-base architecture, but terrain features are composed as separate noise-driven overlays. Its default terrain model and visual outcome are not acceptable to the user.
- **Valleys:** terrain semantics are more explicit and terrain/climate interactions are better integrated, but the implementation is tightly coupled to `BiomeGenOriginal`, and its hydrology is still noise-defined rather than watershed-derived.
- **Shared Luanti foundation:** useful and worth retaining for chunk management, coordinate-based noise, voxel storage, and reusable world-generation passes.

No generator is selected as the VintageMine architecture. Valleys is currently a useful visual reference and source of terrain-shaping ideas, not a complete architectural template.

## 26. Decision log additions

- **D-014 — Prefer interface-level biome access:** VintageMine terrain generation must not depend on a concrete biome-generator class.
- **D-015 — Keep native terrain algorithms in the C++ core:** Lua remains appropriate for data, parameters, registration of content, and bounded post-generation experimentation; a performance-critical core terrain model belongs in C++.
- **D-016 — Reuse the engine's generation pipeline selectively:** Retain stable infrastructure and shared post-processing where it fits, but do not inherit accidental coupling to the stock biome implementation.

## 27. Research status

The source comparison now covers:
- terrain algorithms and default noise parameters;
- climate/biome interaction;
- coordinate-based determinism and chunk bounds;
- emerge-worker ownership;
- caves, caverns, dungeons, ores, and decorations;
- static performance cost model;
- mapgen and biome extension points.

Still open:
- controlled runtime benchmarks;
- empirical tests for chunk-order and seam behavior of all post-processing stages;
- deeper geological/ecological comparison with Vintage Story's Landforms model;
- a final VintageMine generation architecture and implementation plan.

The current document is a research baseline. It should be revised when new evidence appears rather than treated as a frozen specification.


## 28. Existing test coverage and limits of source-level guarantees

### 28.1 What the current unit tests cover

The current native test suite contains two relevant modules:

- `TestNoise` checks fixed 2D/3D noise values, point sampling, bulk sampling, and invalid noise parameters.
- `TestMapgen` checks biome vertical transitions and mapgen world-edge calculations.

These tests protect important primitives, but they do not instantiate V7 or Valleys and compare generated terrain across overlapping chunk regions. They also do not generate the same set of chunks in different orders and compare the resulting map data.

Therefore, the current tests verify deterministic noise samples, not end-to-end mapgen seam or generation-order invariance.

### 28.2 What the implementation establishes

The source supports the following narrower guarantees:

- Terrain noise is sampled using absolute world coordinates and fixed mapgen parameters. The same field value is therefore independent of which chunk samples that coordinate.
- Both generators derive `blockseed` from `full_node_min` and the map seed. For a fixed chunk footprint, the chunk-specific random seed is stable and does not depend on the order in which chunks are requested.
- The footprint is part of the seed input. Changing mapgen chunk dimensions or grouping can change the seed used by chunk-local random operations such as ore/decor placement and cave/dungeon generation. This is a distinction between order independence for a fixed partition and invariance under changing the partition.
- Liquid updates and lighting operate on the extended voxel area. Their final results can depend on the availability and state of neighboring map data; source inspection alone does not establish order-independent results for these stages.

No concrete V7-versus-Valleys seam defect was found in the reviewed terrain formulas. No end-to-end seam-free guarantee has been demonstrated either.

### 28.3 Appropriate empirical test, when needed

A useful integration test should use the actual mapgen pipeline rather than duplicate its formulas:

1. Create two isolated in-memory worlds with identical map seed, mapgen parameters, content definitions, and mapgen chunk size.
2. Generate the same fixed set of adjacent mapgen chunks in different orders in the two worlds.
3. Compare the resulting node content and param2 values over the same world-coordinate region, including chunk boundaries and the generated halo where it is meaningful.
4. Repeat with caves, ores, decorations, liquids, and lighting enabled, then disable individual stages to localize any difference.
5. Keep a separate test for a changed chunk size. Differences there are not automatically defects because chunk-local random placement is intentionally seeded from the chunk footprint.

The existing unit-test setup does not currently provide this end-to-end harness. Building it would require controlled map storage, content/manager setup, and reliable isolation of generation stages. It is not justified as a small source-review test and should be added only if chunk-order invariance becomes a project-level acceptance requirement or an observed defect appears.

### 28.4 Benchmark decision

A controlled V7-versus-Valleys runtime benchmark is also deferred. The source-level work model identifies likely cost centers, but VintageMine has not yet selected a terrain architecture, established its intended world scale, or defined representative content and generation workloads. A benchmark against arbitrary settings would produce numbers without resolving a current design decision.

When those constraints are known, benchmark the same fixed world regions and content under the same build and machine, recording terrain, caves, ores/decorations, liquids, and lighting separately. Until then, the static cost model is sufficient to guide architecture and avoid premature optimization.

### 28.5 Updated conclusions

- The current Luanti tests do not provide end-to-end chunk seam or generation-order coverage for V7/Valleys.
- Coordinate-based terrain noise and footprint-derived chunk seeds support reproducibility for a fixed chunk partition.
- Changing chunk partitioning is a separate compatibility question because chunk-local random generation is seeded from the chunk footprint.
- No runtime performance winner has been established.
- Neither an extensive integration harness nor a benchmark is required to complete this source-level architecture comparison. Both should be driven by VintageMine requirements or a reproducible defect, not added speculatively.

### Decision log additions

- **D-017 — Distinguish order independence from partition invariance:** Reproducibility for a fixed chunk layout does not imply identical random content after changing chunk dimensions or grouping.
- **D-018 — Defer expensive validation infrastructure until required:** Add end-to-end chunk-order tests and runtime benchmarks when VintageMine defines the corresponding acceptance criteria or when an observed issue makes them necessary.


## 29. Vintage Story Landforms as an architectural reference

This section is based on the public Vintage Story world-generation and modding documentation, not a source-code audit of the proprietary implementation. It describes documented concepts and should not be read as a claim that VintageMine should reproduce the complete system.

### 29.1 Generation is organized around multiple spatial fields

The documented pipeline begins by generating several distinct maps, including climate, vegetation-related fields, beach, geological province, and landform. Later stages consume these maps for different purposes.

The terrain-generation overview separates:
1. noise/property maps;
2. landform selection and terrain shape;
3. rock strata;
4. caves;
5. surface block layers;
6. deposits;
7. structures;
8. ponds;
9. vegetation and patches;
10. finalization, lighting, and other finishing work.

This is a more explicit separation of geographic shape, geology, climate, and surface content than the V7/Valleys terrain implementations reviewed above. It is not evidence that every subsystem is physically simulated; the documented maps are procedural inputs to later passes.

### 29.2 Landforms are data-defined terrain profiles

The documented landform definitions are asset data. A landform variant includes:
- octave amplitudes controlling roughness at different scales;
- octave thresholds that suppress or restrict selected contributions;
- vertical key positions;
- vertical density thresholds.

The vertical profile controls how the solid/air threshold changes with elevation, allowing the same landform type to have configurable cliffs, broad slopes, flat coastal bands, or high-altitude tapering. Landform variants can optionally use climate information.

This is an important architectural idea: a landform is not merely a named noise preset. It is a reusable terrain-shaping profile selected from a spatial field and evaluated with configurable multi-scale detail and a vertical density profile.

### 29.3 Geography and geology are distinct

The documented pipeline uses a landform map for terrain shape and a separate geological-province map for rock strata. Rock layers are organized into sedimentary, metamorphic, and igneous groups, with special geological placement rules for some materials.

This separation is relevant to VintageMine: terrain elevation and shape should not determine the geological identity of the entire column by accident. A region can have a landform identity and a separate geological identity, with explicit interactions between them.

### 29.4 Region and chunk stages have explicit dependencies

The WorldGen Concept documentation describes region, map-chunk, and chunk-column data as distinct spatial levels. Generation is divided into passes; the Terrain pass does not require neighboring chunks, while later feature and vegetation passes can require neighbor data. Region-level maps are prepared separately and consumed by lower-level generation.

The useful design principle is not to copy these exact sizes or pass names. It is to distinguish:
- persistent regional context;
- chunk-column terrain construction;
- later content passes that may need neighboring generated data.

This also makes neighbor dependencies explicit instead of relying on incidental overgeneration alone.

### 29.5 What VintageMine should take from this

The strongest ideas worth considering are:

1. **Landform identity as data:** define a set of reusable landform profiles rather than hard-coding every regional terrain style into one algorithm.
2. **Multi-scale terrain controls:** let a landform specify how broad and fine noise contributions affect its shape.
3. **Vertical density profile:** treat the cross-section of a landform as an explicit curve/profile, not only as a heightmap plus independent overlays.
4. **Separate geographic and geological fields:** landform, climate, geology, and hydrology should have distinct identities and data contracts.
5. **Spatial hierarchy:** allow regional context to be generated and retained separately from chunk-level voxel filling.
6. **Explicit pass dependencies:** mark which generation stages are local and which require neighbor data.

Do not copy the fixed number of octave slots, JSON schema, exact stage order, or world hierarchy sizes. Those are implementation details of Vintage Story, not universal requirements.

Sources:
- [Vintage Story: Terrain Generation](https://wiki.vintagestory.at/Terrain_Generation)
- [Vintage Story: Modding WorldGen Concept](https://wiki.vintagestory.at/Modding:WorldGen_Concept)
- [Vintage Story: Modding WorldGen Configuration](https://wiki.vintagestory.at/Modding:WorldGen_Configuration)

## 30. Final architecture synthesis for VintageMine

### 30.1 Comparative result

| System | Useful contribution | Limitation for VintageMine |
|---|---|---|
| V7 | Compositional terrain features; relatively weak coupling to the concrete biome generator; straightforward reuse of shared mapgen infrastructure | Default visual result is not acceptable; geographic relationships between features are mostly implicit in independent fields and formulas |
| Valleys | Explicit river/valley cross-section; terrain-aware climate effects; useful separation of 2D valley geometry and 3D terrain fill | Rivers are not watershed-derived; direct dependency on `BiomeGenOriginal`; no regional landform or geological-province model |
| Vintage Story Landforms (documented concepts) | Data-defined landform profiles; multi-scale shape controls; vertical density profiles; distinct climate, landform, and geology fields; regional/chunk pass hierarchy | Documentation describes concepts and extension surfaces, not enough to reproduce the internal implementation; copying the full system would be premature |

### 30.2 Recommended direction

VintageMine should not select V7 or Valleys as its final terrain architecture. Retain the Luanti infrastructure that already solves chunk storage, coordinate-based noise, voxel manipulation, lighting, and worker management. Replace or extend the terrain model behind a clean contract when gameplay observations justify it.

The most promising direction is a **regional landform model with independent terrain, climate, geology, and hydrology inputs**, followed by chunk-level terrain construction and reusable content passes.

A landform should describe a recognizable terrain family and its vertical profile. Multi-scale fields should shape that family, rather than acting as an unstructured collection of unrelated overlays. Climate and geological province should remain separate regional properties. Hydrology should eventually use drainage relationships if rivers are expected to form a connected system; a noise-defined river corridor is not a substitute for a watershed model.

This is a direction, not a commitment to implement all subsystems immediately. Start with a small number of landform families and a simple terrain profile. Add climate/geology coupling and watershed hydrology only when the game needs them.

### 30.3 Proposed generation responsibilities

The following is a conceptual responsibility split, not a finalized class hierarchy:

- **Regional fields:** stable, seed- and coordinate-based landform, climate, geology, and (later) hydrology context.
- **Landform model:** selects or evaluates a terrain family and its vertical shape profile.
- **Terrain construction:** converts regional context and local detail into solid/air/water voxel data.
- **Surface and ecology:** applies soil, vegetation, and other surface content using terrain and climate context.
- **Subsurface geology:** constructs rock strata and deposits using geological context.
- **World features:** caves, structures, ponds, and other content passes with explicit neighbor requirements.
- **Finalization:** liquids, lighting, and other operations that depend on the completed local/neighbor region.

Avoid turning these responsibilities into a large framework before a playable prototype demonstrates the need. The first implementation should be small and should preserve the ability to replace the landform/terrain algorithm.

### 30.4 Non-goals for the first implementation

- No full atmospheric or climate simulation.
- No tectonic plate simulation.
- No full geological history simulation.
- No watershed hydrology until connected rivers are a real gameplay requirement.
- No attempt to reproduce Vintage Story's complete generation pipeline.
- No custom benchmark framework before representative world settings and performance targets exist.
- No large integration test harness solely to prove the stock generator's behavior in the absence of an observed defect.

### 30.5 Final decisions

- **D-019 — Do not adopt V7 or Valleys wholesale:** reuse their useful algorithms and infrastructure selectively, but do not inherit their overall terrain model as VintageMine's final architecture.
- **D-020 — Use landforms as a first-class concept:** terrain families should have explicit, data-driven shape profiles and multi-scale detail controls.
- **D-021 — Keep geography, climate, and geology distinct:** expose them as separate regional fields with explicit interactions.
- **D-022 — Introduce spatial hierarchy only where it carries meaning:** regional context and chunk-level voxel generation should be separate, without prematurely creating a complex simulation framework.
- **D-023 — Build the smallest playable version first:** begin with a small set of landforms and a replaceable terrain contract; add hydrology, geology, and ecological depth incrementally when gameplay requires them.

### 30.6 Completion status

The source-level V7/Valleys comparison, shared pipeline review, concurrency ownership review, static performance model, extension-point review, current test-coverage review, and documented Vintage Story Landforms comparison are complete.

Runtime benchmarks and empirical chunk-order tests remain intentionally deferred. They are not blockers for the architectural decision because neither would currently select between the reviewed terrain models, and no concrete seam defect has been identified.

The research outcome is a direction for VintageMine's future world-generation design, not an instruction to begin a large implementation immediately.
