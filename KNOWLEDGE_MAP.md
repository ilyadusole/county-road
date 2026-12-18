# County Road - Knowledge Map

This map explains the repository structure, runtime flow, subsystem boundaries, and important dependencies. It combines the Graphify code graph with a manual review of the source files.

- **Repository:** County Road (`county-road`)
- **Source commit:** `4adabd21` (`Merge pull request #2 from jonsole/main`)
- **Graph built:** 2026-12-18
- **Graphify version:** 0.9.130
- **Graph size:** 491 nodes, 1017 edges, 22 communities
- **Extraction confidence:** 999 `EXTRACTED`, 18 `INFERRED`, 0 `AMBIGUOUS`
- **Cycles:** none detected between modules

## 1. What this project is

County Road is a browser-only 3D free-roam driving sandbox. The player drives a rear-wheel-drive sports car around two connected country-road loops, fields, a village, and a skidpad. The world includes procedural terrain, changing weather and seasons, leafy trees and hedges, surface-dependent tire grip, sun shadows, sun glare, headlights, HUD instruments, a mini-map, and optional driving audio.

The app is a static Vite build. It uses Three.js for rendering and has no server, database, or application framework. All game state lives in the browser.

## 2. Graphify artifacts

The generated graph files are in [`graphify-out/`](graphify-out/):

| File | Purpose |
| --- | --- |
| [`graphify-out/graph.json`](graphify-out/graph.json) | Machine-readable code graph: 491 nodes, 1017 links, community IDs, source files, and line numbers |
| [`graphify-out/graph.html`](graphify-out/graph.html) | Interactive graph view |
| [`graphify-out/GRAPH_REPORT.md`](graphify-out/GRAPH_REPORT.md) | Graphify summary with hubs, bridge nodes, and community listings |

`manifest.json`, `.graphify_root`, `.graphify_analysis.json`, `.graphify_build.json`, `.graphify_partition_cache.json`, and `cache/` are local Graphify state. `.gitignore` excludes them from the repository.

### Rebuild the graph

Install the CLI from PyPI as package `graphifyy`, then run:

```sh
graphify extract . --code-only
graphify cluster-only . --no-label
```

Useful queries:

```sh
graphify god-nodes . --top 15
graphify explain "buildForest()"
graphify query "heightAt tire surface" --budget 400
graphify path "main" "heightAt()" --undirected
```

`--code-only` parses the 32 supported code and config files. It skips Markdown, CSS, HTML, images, audio, and other non-code files. Community names are placeholders because the build used `--no-label`. Section 8 gives a hand-written name and meaning for each community.

## 3. System map

```mermaid
flowchart TB
  HTML["index.html · DOM shell"] --> MAIN["main.js · bootstrap and frame loop"]
  MAIN --> INPUT["controls.js + settings.js"]
  MAIN --> SIM["vehicle.js → tires.js"]
  MAIN --> ROADS["roads.js"]
  MAIN --> TERRAIN["terrain.js"]
  TERRAIN --> ROADS
  SCENE["scenery.js"] --> TERRAIN
  SCENE --> SURF["roadSurface.js + landscape.js"]
  SURF --> TERRAIN
  SURF --> TEX["textures.js"]
  SURF --> SKY
  MAIN --> SKY["sky.js + skySettings.js"]
  SKY --> WEATHER["weather.js"]
  MAIN --> GLARE["glare.js"]
  GLARE --> SKY
  GLARE --> TERRAIN
  MAIN --> SHADOWS["shadows.js"]
  SHADOWS --> SKY
  MAIN --> FOREST["forest.js"]
  FOREST --> TREES["trees/*"]
  FOREST --> TERRAIN
  FOREST --> SKY
  MAIN --> GRAPHICS["graphics.js"]
  GRAPHICS -.-> SHADOWS
  GRAPHICS -.-> FOREST
  MAIN --> AUDIO["Web Audio + on-screen touch controls"]
```

### Layer responsibilities

| Layer | Main files | Responsibility |
| --- | --- | --- |
| Browser shell and styles | `index.html`, `style.css` | Pages, canvas container, HUD, map, settings dialog, layout |
| Orchestration | `main.js` | Startup, animation loop, state wiring, recovery, HUD, audio, touch controls |
| Input and settings | `controls.js`, `settings.js`, `skySettings.js`, `graphics.js` | Device discovery, bindings, calibration, saved settings, dialog panels |
| Simulation | `vehicle.js`, `tires.js` | Fixed-step car physics, tires, gearbox, interpolation |
| World geometry | `roads.js`, `terrain.js`, `scenery.js` | Road splines, heights, collision, landmarks, meshes |
| Ground and surfaces | `roadSurface.js`, `landscape.js`, `textures.js` | Road, verge, field, pond, and seasonal shaders |
| Sky and lighting | `sky.js`, `weather.js`, `glare.js`, `shadows.js` | Sun, moon, stars, clouds, mist, fog, wind, glare, cascaded shadows |
| Vegetation | `forest.js`, `trees/*` | Tree and hedge placement, species, geometry, leaves, LOD, impostors |
| Build and delivery | `package.json`, `vite.config.js`, `.github/workflows/pages.yml`, `.github/workflows/update-graph.yml` | Dependencies, scripts, CI tests, audio packaging, Pages deploy, graph refresh |

## 4. Startup and frame loop

### Startup order

`main.js` performs these steps at module load:

1. Read graphics settings and create the renderer, scene, camera, and HUD hooks.
2. Create touch driving controls and the audio controller.
3. Create the sky and load textures.
4. Build the static world with `buildWorld(scene)`.
5. Build the forest with `buildForest(...)` at the selected tree quality.
6. Build the glare overlay, sky settings panel, and graphics settings panel.
7. Apply sky settings and build the car meshes.
8. Create cascaded shadows when graphics shadows are enabled.
9. Load input bindings, build the settings dialog and controls reader.
10. Build the static map image from terrain height, woods, hedges, roads, and landmarks.
11. Create the car at `SPAWN`, add the manual gearbox button, and start the animation loop.

Startup needs WebGL 2. If renderer creation fails, `main.js` shows a message in `#notice` and rethrows.

### Per-frame flow

```mermaid
sequenceDiagram
  participant C as Input devices
  participant M as main.js
  participant V as vehicle.js
  participant W as roads + terrain
  participant S as sky + shadows + glare
  participant F as forest

  C->>M: controls() input
  M->>M: apply touch input and update settings
  alt Settings dialog is open
    M->>M: keep simulation paused, render scene and sky
  else Driving
    M->>V: advance(delta) fixed steps
    V->>W: sample isPaved and slopeAt callbacks
    M->>W: resolveLandmarks and resolveTrees
    M->>M: check pond, world edge, HUD, car pose
    M->>S: update sky, shadows, glare, headlights
    M->>F: update trees near camera and wind
    M->>M: renderer.render(scene, camera)
  end
```

Key facts:

- `createStepper()` in `vehicle.js:153` clamps elapsed frame time to 0.1 s and advances fixed 1/120 s steps. `interpolateCarPose()` smooths visual motion between physics steps.
- `advance` in `main.js:185` calls `stepCar`, then collision resolution. Falling into the pond or crossing `HALF_WORLD` calls `recover()` and returns the car to the nearest road.
- While settings are open, simulation is paused. Sky, audio state, and rendering still update.
- `createSettings()` and `settings.js` own the dialog UI. `main.js:updateBindingHints()` updates the keyboard hint strip after binding changes.
- `updateSky()` updates sky, camera far plane, shadows, glare, headlights, forest wind, and tone-mapping exposure.

## 5. Subsystems

### 5.1 Bootstrap, HUD, audio, and touch controls

**Owner:** `main.js`, `index.html`, `style.css`

- `main.js` is the integration hub. It imports every major subsystem and passes callbacks instead of coupling low-level modules directly.
- `renderCar()` at `main.js:195` places the body on terrain under its wheels, pitches and rolls according to ground heights, steers the front wheels, spins wheels, and drives brake-light intensity.
- `updateCamera()` at `main.js:215` is a chase camera with steering/look input, easing, and terrain clearance.
- `updateHud()` at `main.js:234` updates speed, gear, RPM bar, controller status, and the mini-map car marker. The mini-map base is pre-rendered once from roads, terrain relief, pond, woods, hedges, and landmarks.
- **Audio:** `createDrivingAudio()` at `main.js:384` uses the Web Audio API. It can synthesize engine, intake, rolling, slide, and brake sounds, and it loads six optional MP3 recordings (`idle`, `rev`, `mid`, `high`, `tyre`, `brake`). `loadCarRecordings()` at `main.js:720` analyses engine cycles and aligns samples. If a recording is missing, synthesis still works.
- **Touch:** `createTouchDriving()` at `main.js:854` adds two on-screen joysticks plus reverse, recover, and gear buttons. It activates on coarse-pointer or touch devices and injects its own CSS into the document.
- `weather.test.js` also exercises the weather helpers. `driving.test.js` and `graphics.test.js` cover other subsystems, not the DOM.

**Coupling:** `main.js` and `settings.js` rely on fixed element IDs in `index.html`. The settings dialog tabs are `keyboard`, `devices`, `sky`, and `graphics`.

### 5.2 Input, bindings, and settings dialog

**Owner:** `controls.js`, `settings.js`

`controls.js` has no internal imports. It owns input state and browser storage key `county-road-controls-v1`.

Key symbols:

- `KEY_ACTIONS`, `DEVICE_ACTIONS`, `defaultKeys()` define named gameplay actions and default keys.
- `loadBindings()` and `saveBindings()` persist keyboard and per-device profiles.
- `deviceKey()` and `deduplicateFanatec` logic identify devices and remove duplicate Fanatec interfaces.
- `rawValue()` and `bindingValue()` read and calibrate axes, buttons, dead zones, inversion, and trigger ranges.
- `readGamepad()` and `createControls()` read connected gamepads, merge devices by strongest input, overlay keyboard input, and turn pulse actions into one-shot edges.

`settings.js` renders the dialog and imports binding helpers from `controls.js`:

- Keyboard tab: press a key to bind, Backspace to clear, Escape to cancel. Assigning an existing key swaps the conflicting binding.
- Devices tab: pick a device, choose an axis or button, use **Detect**, set calibration points, dead zone, and inversion, and view live raw and calibrated values.
- Sky and graphics tabs are filled by `skySettings.js` and `graphics.js`.
- The dialog opens from the Settings button or Escape. Closing cancels capture and returns focus to the game.

Invariants and risks:

- Pausing clears held keys and returns zero driving input, but connected device status remains available.
- Saved device profiles are read without deep schema validation. Corrupted storage is handled at the top-level parse only.
- `settings.js` mutates the shared config object directly and calls `onChange` after each save.

### 5.3 Driving simulation and tires

**Owner:** `vehicle.js`, `tires.js`

`vehicle.js` models a 1450 kg rear-wheel-drive car with a 2.62 m wheelbase, 1.6 m track, six gears, and a 3.63 final drive. The fixed step is `STEP = 1/120` s.

Key symbols:

- `createCar()` at `vehicle.js:18` creates pose, velocity, gear, RPM, slip, and body acceleration state.
- `shiftGear()` at `vehicle.js:27` handles sequential shifting with speed, RPM, and shift-delay guards.
- `stepCar()` at `vehicle.js:49` advances steering, engine/gearbox state, four wheel loads, tire forces, slope gravity, body pitch/roll, and velocity.
- `createStepper()` at `vehicle.js:153` and `interpolateCarPose()` at `vehicle.js:167` separate fixed simulation from display.

`tires.js` exports `tireForces()` at `tires.js:21` and surface tables for asphalt and grass. Asphalt gives sharper turn-in, stronger grip, and less drag. Grass gives slower cornering response, more rolling drag, and more grip loss at speed and when sliding. `stepCar` samples each contact separately using the `isPaved` callback passed from `main.js`.

Invariants and risks:

- Fixed-step determinism is required by replay tests and render interpolation tests.
- `stepCar` uses a module-level `gradient` array, so it is not re-entrant.
- Tire behavior is empirical and tuned against concrete test expectations. Changes to constants can break handling tests.
- `driving.test.js` covers acceleration, braking, countersteer, cornering, steering direction, deterministic replay, interpolation, road recovery, verge effects, independent wheel surfaces, tire force response, calibrated devices, standard gamepads, and remapped keyboard plus pedals.

### 5.4 Roads, terrain, collision, and scenery

**Owner:** `roads.js`, `terrain.js`, `scenery.js`

`roads.js` defines world limits and road geometry:

- Constants: `HALF_WORLD`, `PAD`, `SPAWN`, `LANDMARKS`, `JOINTS`.
- `roads` contains five sampled roads: main road, west loop, east loop, cross road, and skidpad spur.
- `isPaved(x, z)` checks the skidpad and road-segment distance against interpolated half-width.
- `nearestRoad(x, z, heading)` returns the nearest road pose for recovery.
- `resolveLandmarks()` pushes the car out of landmark boxes and cuts speed and yaw.

`terrain.js` defines terrain shape and placement:

- `heightAt(x, z)` and `slopeAt(x, z)` are the shared height and slope queries. They use a 2.5 m grid over the drivable area and natural terrain outside it.
- `natural()` combines noise, hills, ridges, a valley, a crest, the pond hollow, and distant hills.
- Road heights are blended with the terrain, pinned at junctions and pads, smoothed, and capped by `MAX_GRADE`.
- `POND`, `VILLAGE`, `WOODS`, and `HEDGES` define world features.
- `inPond()` triggers recovery when the ground is under pond level.
- `resolveTrees()` uses a 20 m spatial grid over woods and hedges to push the car out and reduce speed and yaw.

`scenery.js` builds Three.js content:

- `buildWorld(scene)` at `scenery.js:63` creates terrain, road strips, verge strips, village edges, marker posts, junction and pad disks, skidpad rings, barn, and water tower.
- `buildCar(scene)` at `scenery.js:148` creates body and glass shells, wheels, brake and lamp materials, spotlights, and glow sprites.

Invariants and risks:

- `terrain.js` mutates imported `LANDMARKS` and road point heights during module initialization. Import order matters.
- Generation must stay deterministic. The road, height, and placement data are created at module load.
- All vegetation is solid, including hedges. Placement of trees and hedges must agree with collision and rendering.
- `heightAt()` outside the grid uses natural terrain, while the playable edge is enforced separately through `HALF_WORLD`.

### 5.5 Surfaces, textures, and landscape

**Owner:** `roadSurface.js`, `landscape.js`, `textures.js`

- `textures.js` exports shared `TEX` and `loadTextures()`. It loads seven texture sets from `public/textures/` through `BASE_URL + 'textures/'`, with color, normal, and roughness maps where available. Color maps use sRGB; all use repeat wrapping and anisotropy. `TEX` must be loaded before any material or terrain build.
- `roadSurface.js` builds asphalt and verge materials, road strips, village kerbs/footways, and marker posts. Shaders use road-space attributes (`aRoad`, `aInfo`) for ragged edges, wheel tracks, patches, potholes, paint, and the gravel-to-grass verge blend.
- `landscape.js` builds the ground mesh: a fine inner grid aligned with the physics grid, a coarser outer grid up to `TERRAIN_SIZE`, a seam skirt, and the pond mesh. Its shader blends grass types, farm fields, hedgerows, steep-slope mud, pond water, and seasonal tint. `setGroundSeason()` at `landscape.js:23` updates shared grass uniforms.

Both surface modules use `sky.js:addCloudShadows()` so materials receive the shared cloud-shadow uniforms. `customProgramCacheKey` is used for shader variants. There are no unit tests for these files; GLSL or material mistakes show up only in a browser.

### 5.6 Sky, weather, glare, and shadows

**Owner:** `sky.js`, `weather.js`, `glare.js`, `shadows.js`, `skySettings.js`

`weather.js` owns time, season, and weather logic:

- `seasonFor(day)` computes `bare`, `autumn`, `fresh`, `dry`, grass color multipliers, and grass length.
- `moonAge()` and `moonIllumination()` compute moon phase and light.
- `weatherFor(settings, day, hours)` picks deterministic mist and low-cloud values, or applies explicit settings.
- `LowCloud` models volumetric low cloud in the same mathematical family as `FIELD_GLSL`.
- `fog4`, `fogUniforms`, `FIELD_GLSL`, and `installVolumetricFog()` install shared fog shader code into Three.js shader chunks.

`sky.js` owns the visual sky and light state:

- `sunPosition()` and `moonPosition()` compute elevation and azimuth; `skyDir()` converts them to direction vectors.
- `CLOUD_TYPES` and `cloudUniforms` define cloud looks and shared uniforms.
- `addCloudShadows()` injects cloud shadow support into materials.
- `createSky()` at `sky.js:392` returns `setTime`, `setClouds`, `setWeather`, `setWind`, `setStars`, `update`, `state`, `hemi`, and `sun`.
- `setTime()` updates the sky dome, sun and hemisphere lights, fog and haze, twilight, stars, moon, exposure, and cloud light.
- `update()` moves the sky with the camera, drifts clouds, updates low cloud and mist, reduces visibility, dims the sun, hides stars/clouds in poor visibility, and updates fog uniforms.

`skySettings.js` owns storage key `county-road-weather` and migrates the old `county-road-sky` key. `SKY_DEFAULTS`, `loadSkySettings()`, and `createSkySettings()` provide the Sky & Weather tab. A change updates the shared object immediately, saves it, and calls `onChange`, which maps to `applySky()`.

`glare.js` exports `createGlare()`. Every six frames it marches from the camera toward the sun to test for terrain occlusion, checks cloud cover, and blends two DOM overlay elements. It depends on `terrain.heightAt` and `sky.cloudUniforms`.

`shadows.js` exports `SHADOW_LEVELS` and `createShadows()`. It uses Three.js `CSM` cascaded shadow maps:

| Level | Map size | Cascades | Range |
| --- | --- | --- | --- |
| low | 1024 | 2 | 250 m |
| medium | 2048 | 3 | 500 m |
| high | 2048 | 4 | 900 m |

`createShadows()` hides the original sky sun light, wraps lit materials through `csm.setupMaterial` while preserving earlier `onBeforeCompile` hooks, and updates from `sky.sun` and `sky.state`.

Invariants and risks:

- `LowCloud` CPU sampling should stay numerically aligned with the GLSL fog/cloud field. A mismatch can cause visible camera popping.
- `cloudUniforms` are shared by reference across sky, glare, terrain, and forest materials.
- `setClouds` should run before `update` for coherent cloud height and coverage.
- Shadow setup supports Lambert, Standard, and Phong materials. New lit material types need an explicit path.
- `weather.test.js` has 4 tests covering moon dates, overcast cover, mist/low-cloud switches, and seasons.

### 5.7 Forest and trees

**Owner:** `forest.js`, `trees/trees.js`, `trees/fluffy.js`, `trees/treeShapes.js`, `trees/species.js`, `trees/lod.js`, `trees/impostor.js`

```mermaid
flowchart LR
  WOODS["terrain.js WOODS + HEDGES"] --> ALL["forest.js allTrees + allBushes"]
  ALL --> BUILD["buildForest()"]
  BUILD --> LOD["CrownLod · lod.js"]
  BUILD --> FLUFFY["fluffy.js crowns and wood"]
  BUILD --> IMP["bakeImpostors · impostor.js"]
  FLUFFY --> SHAPE["treeShapes.js"]
  FLUFFY --> SPECIES["species.js"]
  LOD --> SPECIES
  IMP --> SPECIES
  SKY["sky.addCloudShadows"] --> BUILD
  MAT["material hook"] --> LOD
```

`forest.js`:

- `TREE_QUALITY` controls leafy range (70/120/200 m), bush range (35/60/90 m), leaf-card detail, texture tiling, leaf size, and close-wood distance.
- `allTrees()` fills `WOODS` and attempts to add up to 2,600 countryside trees outside the playable area. Trees inside `HALF_WORLD + 18` are skipped, so the actual count is lower.
- `allBushes()` turns `HEDGES` into hawthorn bushes and writes `w`, `h`, `turn`, `shape`, and `tint` geometry fields back into hedge records.
- `buildForest()` at `forest.js:126` creates shared materials, caches wood geometry, bakes impostor atlases, builds instanced trunks and three `CrownLod` groups (broadleaf, conifer, hedge), and returns `{ materials, update, setSeason, setWind }`.
- `update(position)` refreshes LOD visibility around the camera. `setSeason()` changes leaf state and twig visibility. `setWind()` updates sway uniforms.

`trees/species.js` defines 6 broadleaf trees, 10 conifers, and hawthorn for hedges (17 entries total), plus bark and trunk data. `speciesAt()` uses position hashes so placement is stable. `leafState()` computes bareness and leaf color from day of year. Evergreens stay green.

`trees/treeShapes.js` creates deterministic broadleaf crown layouts shared by drawing and collision. `crownShape()` caches clump data by seed; `crownOf()` maps it to tree dimensions.

`trees/trees.js` builds low-level crowns, trunks, and shared leaf shading. `trees/fluffy.js` holds most of the leafy geometry: leaf atlas, card placement, crown and branch geometry, shader material, depth material, picking helpers, and conifer builders.

`trees/lod.js`:

- `CrownLod` swaps leafy and solid crown `InstancedMesh` groups by camera distance with hysteresis.
- During a tier change, both versions render for `FADE_TIME` and discard complementary dither pixels.
- `addCloseSwitch()` and `addLodFade()` wrap existing material shader hooks.
- Wood meshes are created lazily and cached by shape and species.

`trees/impostor.js`:

- `bakeImpostors()` renders albedo, normal/leaf-fall, and bark atlases into row and column tiles.
- `makeImpostor()` renders distant crowns as upright camera-facing cards with elevation/azimuth blending, seasonal leaf fall, bark, and lighting.
- `impostorGeometry()` builds the card geometry.

Invariants and risks:

- Placement and random call order must stay deterministic. Tests cover season behavior, not tree geometry.
- `allBushes()` mutates `HEDGES` objects.
- `setLeafDetail()` affects only the first atlas. `LEAF_ROWS` must stay aligned with leaf forms and species aliases.
- LOD shader hooks rely on chunk names and on caller-set `closeUniforms.uCloseR`.
- Deep graph connections: `buildForest()` is the highest-degree symbol (32 edges) and connects to LOD, impostor, species, shape, lighting, and terrain code.

### 5.8 Graphics, build, tests, and delivery

**Owner:** `graphics.js`, `graphics.test.js`, `package.json`, `vite.config.js`, `.github/workflows/pages.yml`, `.github/workflows/update-graph.yml`

`graphics.js` defines:

- `RESOLUTION`: low (1x, 1024x768 cap), medium (1.25x, 1920x1080 cap), high (2x, 2560x1440 cap), native (screen resolution).
- `SHADOWS`: off, low, medium, high.
- `TREES`: low, medium, high.
- `PRESETS`: low, medium, high.
- `autoPreset()`: low on coarse pointers, medium otherwise.
- `loadGraphics()` and `saveGraphics()` use localStorage key `county-road-graphics`.
- `createGraphicsSettings()` builds four selects. Resolution changes apply immediately; shadows or trees changes call reload.

Tests:

| File | Tests | Coverage |
| --- | --- | --- |
| `driving.test.js` | 13 | Vehicle physics, tires, surface sampling, replay, interpolation, road recovery, bindings, gamepad and pedal input |
| `weather.test.js` | 4 | Moon phase, overcast cloud, mist/low-cloud overrides, seasons |
| `graphics.test.js` | 3 | Auto default, preset/custom persistence, bad saved data fallback |

Scripts in `package.json`:

- `npm run dev` -> Vite dev server
- `npm run build` -> static production build
- `npm run preview` -> Vite preview server
- `npm test` -> `node --test`

Runtime and build versions:

- Node.js 22.12 or newer is documented in `README.md`.
- CI uses Node.js 24.
- Runtime dependency: `three ^0.187.0`.
- Dev dependency: `vite ^8.3.8`.
- `vite.config.js` sets `base: './'`, so assets resolve relative to the deployed path.

CI workflow `.github/workflows/pages.yml`:

1. Runs on pushes to `main` or manual dispatch.
2. Runs `npm ci`, `npm test`, and `npm run build`.
3. Downloads six licensed MP3 recordings into `dist/audio` and writes `dist/audio/credits.txt`.
4. Uploads `dist` as the Pages artifact.
5. Deploys only from the default branch.

`.github/workflows/update-graph.yml` runs on every push to any branch except changes only under `graphify-out/` or `KNOWLEDGE_MAP.md`, and on manual dispatch. It installs `graphifyy`, runs the code graph build, and commits changed `graph.json`, `graph.html`, and `GRAPH_REPORT.md` back to the same branch with `[skip ci]`.

Risks:

- Deployment depends on six external Freesound URLs. A failed download fails the build. The app still has synthesized fallback audio at runtime, but the deployed audio files are absent until packaging succeeds.
- README Node minimum and CI Node version differ. CI is the tested version.
- `loadGraphics()` validates field names, but `createGraphicsSettings()` assumes the passed object already has the expected shape.

## 6. File index

| File | Role | Graphify community |
| --- | --- | --- |
| `index.html` | DOM shell, HUD, map, settings dialog | Not parsed |
| `style.css` | HUD, settings, and layout styles | Not parsed |
| `main.js` | Bootstrap, loop, HUD, audio, touch controls, sky apply/update | C3, C14, C15, C16, C17, C21, parts of C0/C1 |
| `controls.js` | Input actions, bindings, calibration, persistence | C2 |
| `settings.js` | Keyboard and device settings UI | C2, C17 |
| `vehicle.js` | Car physics, gearbox, stepper, pose interpolation | C2, C15 |
| `tires.js` | Surface-dependent tire force model | C2 |
| `roads.js` | Road splines, lookup, recovery, landmark collision | C11, C0, C15 |
| `terrain.js` | Heights, slopes, pond, woods, hedges, tree collision | C0, C15 |
| `scenery.js` | World and car mesh construction | C0 |
| `roadSurface.js` | Asphalt/verge materials and roadside details | C0 |
| `landscape.js` | Ground mesh and seasonal ground shader | C0, C1 |
| `textures.js` | Texture set loader and shared `TEX` | C0 |
| `sky.js` | Sky dome, sun, moon, stars, clouds, light state | C1, C0 |
| `skySettings.js` | Sky/weather settings and persistence | C1 |
| `weather.js` | Seasons, moon, weather selection, fog/cloud field | C1 |
| `glare.js` | Screen-space sun glare overlay | C0 |
| `shadows.js` | Cascaded shadow maps and material hooks | C19 |
| `forest.js` | Forest placement, quality, build, update | C6, C13, C7, C3 |
| `trees/trees.js` | Low-level crowns, trunks, leaf shading | C9, C13, C6 |
| `trees/treeShapes.js` | Deterministic crown shape generation | C9 |
| `trees/fluffy.js` | Leafy crown and wood geometry and shaders | C5, C13, C20, C6 |
| `trees/species.js` | Species tables and seasonal leaf state | C7, C6, C18 |
| `trees/lod.js` | Crown LOD switching, fades, wood switches | C6, C18 |
| `trees/impostor.js` | Distant tree impostor atlas and cards | C6, C13 |
| `graphics.js` | Graphics options, presets, storage, UI | C12 |
| `graphics.test.js` | Graphics tests | C12 |
| `driving.test.js` | Driving and input integration tests | C2 |
| `weather.test.js` | Weather, moon, and season tests | C1 |
| `package.json` | Scripts and dependencies | C10 |
| `vite.config.js` | Vite configuration | C10 |
| `.github/workflows/pages.yml` | Test, build, audio packaging, deploy | C4 |
| `.github/workflows/update-graph.yml` | Rebuild and commit the graph on pushes | C8 |
| `README.md` | User and developer guide | Not parsed |
| `public/textures/*` | 7 CC0 texture sets and credits | Not parsed |

## 7. Shared state and persistence

| State | Owner | Storage or lifetime | Consumers |
| --- | --- | --- | --- |
| Car pose and physics | `vehicle.js` | In memory, updated at 120 Hz | `main.js` (HUD, camera, audio, rendering) and collision/recovery helpers |
| Previous and interpolated car pose | `main.js` | Per frame | `renderCar()`, `updateCamera()`, `updateHeadlights()` |
| Keyboard and device bindings | `controls.js` | `localStorage['county-road-controls-v1']` | `createControls()`, `settings.js` |
| Sky and weather choices | `skySettings.js` | `localStorage['county-road-weather']` (migrates `county-road-sky`) | `applySky()`, `updateSky()`, weather, headlights, wind, and sky logic |
| Graphics choices | `graphics.js` | `localStorage['county-road-graphics']` | Renderer resolution, shadows, forest quality, settings UI |
| Canvas resolution | `graphics.js`, `main.js` | Loaded from graphics settings at startup; applied by `resize()` | Renderer, camera aspect, shadows, and sky visibility distance |
| Sky runtime state | `sky.js` | `sky.state`, updated every frame | Shadows, glare, headlights, camera far plane, exposure |
| Cloud shadow uniforms | `sky.js` | Shared object `cloudUniforms` | `roadSurface.js`, `landscape.js`, `forest.js`, `glare.js` |
| Fog shader chunk | `weather.js` | Global `ShaderChunk` override | Sky and standard materials |
| Seasonal ground state | `landscape.js` | `groundUniforms` | Ground shader |
| Forest state | `forest.js` | Materials, LOD groups, cached wood meshes | Renderer, shadows, main update |
| Touch input state | `main.js` | DOM stick state per session | Frame input |
| Audio state | `main.js` | Web Audio graph and optional recordings | Per-frame audio mix |

## 8. Graphify community overlay

These names are a manual overlay on Graphify's placeholder community names. Counts come from `graphify-out/graph.json`, which is authoritative. `GRAPH_REPORT.md` lists lower per-community counts, though both files report 491 nodes in total. Graphify assigns community IDs during clustering, so the IDs and counts can change after a rebuild even when the subsystem names stay the same.

| ID | Suggested name | Nodes | Main files / role |
| --- | --- | --- | --- |
| C0 | Terrain, scenery, surfaces, glare | 69 | `terrain.js`, `scenery.js`, `landscape.js`, `roadSurface.js`, `glare.js`, `textures.js`, with small parts of `main.js`, `sky.js`, and `roads.js` |
| C1 | Sky, weather, fog, sky settings | 66 | `sky.js`, `weather.js`, `skySettings.js`, `weather.test.js`, part of `landscape.js` and `main.js` |
| C2 | Driving, input, settings, tests | 59 | `controls.js`, `settings.js`, `vehicle.js`, `tires.js`, `driving.test.js` |
| C3 | Main orchestration and state | 38 | `main.js` core loop and state, plus a `forest.js` touchpoint |
| C4 | GitHub Pages workflow | 34 | `.github/workflows/pages.yml` |
| C5 | Leafy tree geometry and shading | 27 | `trees/fluffy.js` crowns, branches, wood, bark shading |
| C6 | Forest assembly, LOD, and impostor integration | 26 | `forest.js`, `trees/lod.js`, `trees/impostor.js`, parts of `trees/species.js` and `trees/fluffy.js` |
| C7 | Species data and leaf state | 21 | `trees/species.js`, plus a `forest.js` helper |
| C8 | Knowledge-graph update workflow | 21 | `.github/workflows/update-graph.yml` |
| C9 | Low-level tree shapes and geometry helpers | 21 | `trees/trees.js`, `trees/treeShapes.js` |
| C10 | Package manifest and Vite config | 16 | `package.json`, `vite.config.js` |
| C11 | Road geometry and lookup | 15 | `roads.js` |
| C12 | Graphics settings and tests | 14 | `graphics.js`, `graphics.test.js` |
| C13 | Forest build and leafy crown integration | 12 | `buildForest()`, `fluffyCrown()`, `leafTexture()`, and impostor/tree helper nodes |
| C14 | Recorded audio loading and cycle analysis | 9 | `main.js` audio recording helpers |
| C15 | Recovery, solver hook, collision, and car creation | 8 | `main.js` advance/recover, `terrain.js`, part of `roads.js`, and `vehicle.js` `createCar()` |
| C16 | Touch joystick overlay and resize | 8 | `main.js` touch controls and resize helper |
| C17 | Synthesised driving audio and UI hints | 7 | `main.js` Web Audio graph, `keyLabel()`, `updateBindingHints()` |
| C18 | Crown LOD switching and fade | 7 | `CrownLod`, `leafName()`, and LOD methods |
| C19 | Cascaded shadows | 5 | `shadows.js` |
| C20 | Fluffy conifer and card builder | 5 | `trees/fluffy.js` conifer/card internals |
| C21 | HUD and map helpers | 3 | `main.js` `updateHud()`, map transforms |

### Graph hubs

Top connected symbols from Graphify:

1. `buildForest()` - 32 edges
2. `createSettings()` - 23 edges
3. `heightAt()` - 19 edges
4. `three` - 19 edges
5. `renderDevice()` - 17 edges
6. `createSky()` - 16 edges
7. `buildWorld()` - 14 edges
8. `crownWood()` - 13 edges
9. `noise3()` - 12 edges
10. `addCloudShadows()` - 11 edges

Highest-degree files: `main.js` (120), `forest.js` (60), `trees/fluffy.js` (46), `terrain.js` (41), `sky.js` (39), `scenery.js` (30), `driving.test.js` (28), `trees/species.js` (26), `roads.js` (24), `weather.js` (24).

Important bridges:

- The `three` dependency reference (`ref_three`, from `package.json`) connects 10 communities through rendering and shared utilities.
- `buildForest()` links forest assembly (C13) to terrain, the main loop, leafy geometry, species, LOD, and impostor code.
- `createSettings()` links the input/driving modules (C2) to the main loop (C3).
- `heightAt()` is the shared height contract across terrain, collision, scenery, camera, glare, forest, and tree placement.

### Edge mix

| Relation | Count |
| --- | --- |
| `contains` | 435 |
| `calls` | 291 |
| `imports` | 174 |
| `imports_from` | 81 |
| `indirect_call` | 18 |
| `method` | 11 |
| `re_exports` | 3 |
| `declares` | 2 |
| `dynamic_import` | 2 |

There are 252 cross-community edges and no import cycles.

### Graph gaps

- `weather.test.js` has only a file-level node. Its four tests and helper imports are not represented as separate symbols.
- `vite.config.js` has no parsed symbols.
- `index.html`, `style.css`, `README.md`, textures, and workflow details such as shell commands and downloaded asset URLs are not fully represented in the code graph.
- Community names are placeholders in the generated files. The overlay in section 8 supplies readable names without modifying `graph.json`.
- The graph records structure, not gameplay meaning. Use this map together with the graph for architecture questions.

## 9. Commit themes

The 28 commits in the repository history before this map was added build the project in these groups:

1. Initial game and GitHub Pages publishing.
2. Analog controls, keyboard and controller bindings, wheel detection, mobile joysticks, manual sequential gearbox, and recorded V6 audio.
3. Driving physics, surface feel, tire tuning, and deterministic replay.
4. Sky, weather, landscape, and headlights ported from RC Flight Sim.
5. Hills, valleys, winding roads, road dressing, photographic textures, and sun shadows.
6. Leafy trees and hedgerows ported from RC Flight Sim.
7. Configurable graphics presets.
8. Cascaded sun shadows with near-to-far quality levels.

## 10. Architectural observations and hotspots

### Strong boundaries

- `roads.js` and `terrain.js` provide geometry queries and generated world data. Both create or mutate data at module load, and `terrain.js` mutates imported road and landmark objects. `main.js` injects `isPaved` and `slopeAt` into `stepCar`, so `vehicle.js` does not import world modules.
- `tires.js` has no world imports. Surface choice comes through the callback.
- Forest rendering depends on terrain and sky, but not on the car or HUD.
- Settings modules write to isolated localStorage keys. One bad saved section does not block the others.
- `graphics.js`, `controls.js`, and `weather.js` have focused logic that can be tested in Node without a browser.

### Hotspots

- `main.js` is 1,051 lines and owns many unrelated concerns: startup, HUD, map drawing, audio, touch UI, and frame orchestration. Most changes that touch gameplay cross this file.
- `trees/fluffy.js` is 909 lines and combines geometry, shaders, materials, and picking. Small changes can affect leaves, LOD fades, impostors, and shadows together.
- `sky.js` is 600 lines and changes global shader state (`fog4`, cloud uniforms) shared by several material systems.
- `terrain.js` mutates imported road and landmark objects at module load. Tests or tools that import it have those side effects.
- `buildForest()` and `createSettings()` are the main cross-boundary symbols. Changes there should include checks in their dependent subsystems.

### Checks available in the repo

- `npm test` runs 20 Node tests across driving/input, weather, and graphics.
- `npm run build` checks the Vite production bundle.
- The graph itself can be refreshed with `graphify extract . --code-only` and `graphify cluster-only . --no-label`.
- Browser-only behavior (GLSL shaders, WebGL rendering, shadows, DOM layout, touch controls) is not covered by Node tests. Verify those in a browser after changes.

## 11. Suggested reading order

1. `README.md` - player features and controls.
2. `index.html` - visible UI shells and element IDs.
3. `main.js` - startup, loop, and integration.
4. `vehicle.js` and `tires.js` - core driving behavior.
5. `roads.js` and `terrain.js` - world geometry and collision.
6. `sky.js` and `weather.js` - environment and time model.
7. `forest.js` and `trees/*` - vegetation and LOD pipeline.
8. `controls.js` and `settings.js` - input and settings UI.
9. `graphics.js`, `package.json`, and `.github/workflows/pages.yml` - options and delivery.
