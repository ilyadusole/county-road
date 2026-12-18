# Graph Report - county-road  (2026-12-18)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 491 nodes · 1017 edges · 22 communities
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 18 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `850f5cf8`
- Built from commit: `ee3b84f1`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21

## God Nodes (most connected - your core abstractions)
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

## Surprising Connections (you probably didn't know these)
- `buildForest()` --calls--> `CrownLod`  [EXTRACTED]
  forest.js → trees/lod.js
- `buildForest()` --calls--> `coniferWood()`  [EXTRACTED]
  forest.js → trees/fluffy.js
- `buildForest()` --calls--> `crownBranches()`  [EXTRACTED]
  forest.js → trees/fluffy.js
- `buildForest()` --calls--> `crownWood()`  [EXTRACTED]
  forest.js → trees/fluffy.js
- `buildForest()` --calls--> `fluffyConifer()`  [EXTRACTED]
  forest.js → trees/fluffy.js

## Import Cycles
- None detected.

## Communities (22 total, 0 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (61): createGlare(), visible(), forward, projected, smooth(), addGroundDetail(), buildTerrain(), gridMesh() (+53 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (50): setGroundSeason(), applySky(), CLOUD_TYPES, cloudLayer(), _cloudSun, _cloudTop, createSky(), setTime() (+42 more)

### Community 2 - "Community 2"
Cohesion: 0.09
Nodes (52): bindingValue(), buttonAction(), centeredAction(), clamp(), createControls(), deduplicateFanatec(), defaultDevice(), defaultKeys() (+44 more)

### Community 3 - "Community 3"
Cohesion: 0.06
Nodes (35): TREE_QUALITY, base, bindings, camera, car, controllerStatus, controls, drivingAudio (+27 more)

### Community 4 - "Community 4"
Cohesion: 0.06
Nodes (33): runs-on, steps, concurrency, cancel-in-progress, group, environment, if, needs (+25 more)

### Community 5 - "Community 5"
Cohesion: 0.10
Nodes (19): barkShade(), between(), CARDS, cardUniforms, coniferWood(), crooked(), crownBranches(), crownWood() (+11 more)

### Community 6 - "Community 6"
Cohesion: 0.11
Nodes (22): allTrees(), BUSH_SEEDS, CONIFER_NAMES, _crownM, dressTree(), _o, TRUNK_SEEDS, _trunkM (+14 more)

### Community 7 - "Community 7"
Cohesion: 0.13
Nodes (19): treeMatrices(), _a, _b, barkColor(), bushSpeciesAt(), CONIFER, CONIFER_MIX, CONIFER_TOTAL (+11 more)

### Community 8 - "Community 8"
Cohesion: 0.10
Nodes (20): concurrency, cancel-in-progress, group, jobs, update, name, on, push (+12 more)

### Community 9 - "Community 9"
Cohesion: 0.25
Nodes (19): blobCrown(), broadleafCrown(), conifer(), coniferTrunk(), ni(), shade(), simpleTrunk(), taperedTube() (+11 more)

### Community 10 - "Community 10"
Cohesion: 0.14
Nodes (14): dependencies, three@^0.187.0, devDependencies, vite@^8.3.8, name, private, scripts, build (+6 more)

### Community 11 - "Community 11"
Cohesion: 0.16
Nodes (13): grid, HALF_WORLD, isPaved(), key(), MAX_HALF, nearestRoad(), PAD, project() (+5 more)

### Community 12 - "Community 12"
Cohesion: 0.22
Nodes (9): autoPreset(), createGraphicsSettings(), loadGraphics(), PRESETS, RESOLUTION, saveGraphics(), SHADOWS, touchFirst() (+1 more)

### Community 13 - "Community 13"
Cohesion: 0.24
Nodes (12): allBushes(), buildForest(), addLod(), bushMatrix(), fluffyCrown(), fluffyDepthMaterial(), leafTexture(), makeFluffy() (+4 more)

### Community 14 - "Community 14"
Cohesion: 0.25
Nodes (8): alignEngineCycle(), centerAndLevel(), createRecordingVoice(), engineCycle(), findEnginePeriod(), frictionLoop(), loadCarRecordings(), repeatCorrelation()

### Community 15 - "Community 15"
Cohesion: 0.25
Nodes (8): advance, announce(), recover(), resolveLandmarks(), inPond(), resolveTrees(), slopeAt(), createCar()

### Community 16 - "Community 16"
Cohesion: 0.29
Nodes (5): createDriveStick(), createTouchDriving(), clear(), updateAvailability(), resize()

### Community 17 - "Community 17"
Cohesion: 0.29
Nodes (5): createDrivingAudio(), buildGraph(), select(), updateBindingHints(), keyLabel()

### Community 18 - "Community 18"
Cohesion: 0.38
Nodes (3): CrownLod, now(), leafName()

### Community 19 - "Community 19"
Cohesion: 0.40
Nodes (3): createShadows(), LIT, SHADOW_LEVELS

### Community 20 - "Community 20"
Cohesion: 0.40
Nodes (3): cardPusher(), a, fluffyConifer()

### Community 21 - "Community 21"
Cohesion: 0.67
Nodes (3): mapX(), mapZ(), updateHud()

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `three` connect `Community 10` to `Community 0`, `Community 1`, `Community 3`, `Community 5`, `Community 6`, `Community 7`, `Community 9`, `Community 11`, `Community 19`?**
  _High betweenness centrality (0.144) - this node is a cross-community bridge._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.058823529411764705 - nodes in this community are weakly interconnected._
- **Why does `createSettings()` connect `Community 2` to `Community 3`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.052214452214452214 - nodes in this community are weakly interconnected._
- **Why does `buildForest()` connect `Community 13` to `Community 0`, `Community 3`, `Community 5`, `Community 6`, `Community 7`, `Community 9`, `Community 18`, `Community 20`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.08942139099941554 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.05547652916073969 - nodes in this community are weakly interconnected._