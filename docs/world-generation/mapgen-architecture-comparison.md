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
