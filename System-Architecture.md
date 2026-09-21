# System Architecture

EcoSculptor has two subsystems that meet in `AnimalManager`: a **terrain and player** side that counts tiles and money, and an **animal and ML** side where the trained agents live.

```mermaid
flowchart LR
    Player([Player click]) --> PI[PlayerInput]
    PI --> TC[TileChanger]
    TC -- charges price --> EM[EconomyManager]
    TC -- new / old tile --> TM[TileManager]
    TM -- category counts --> UI[Tile count UI]
    TC -- SpawnAnimals --> AM[AnimalManager]
    AM -- reads counts --> TM
    AM -- reads rules --> Rules[(AnimalSpawnRules)]
    AM -- instantiates --> Agents

    subgraph Agents [ML-Agents policies]
        P[PreyAnimal]
        H[HunterAnimal]
        A[AlphaHunterAnimal]
    end

    Agents -- kill / meal: +100 --> EM
    Agents -- destroyed --> AM
    Time[TimeManager] --> Light[LightingManager]
    Time -- season change --> TM
    AM -- starts loss watch --> Time
```

## Components

| Area | Classes | Responsibility |
|---|---|---|
| Grid | `HexGrid`, `Hex`, `HexCoordinates`, `Direction` | Hex map, neighbor lookup, food growth on river-adjacent grass |
| Player input | `PlayerInput`, `SelectionManager`, `TileChanger`, `CameraController` | Hover outline, tile replacement, camera |
| Tile bookkeeping | `TileManager`, `TileDataManager`, `TileClassifier` | Counts per tile category, UI counters, winter |
| Economy | `EconomyManager` + `TilePriceCatalog`, `EatingPriceCatalog`, `DeathPriceCatalog` | Essence balance and price tables (ScriptableObjects) |
| Population | `AnimalManager`, `AnimalSpawnRules` | Spawning by terrain rules, animal lists |
| Agents | `PreyAnimal`, `HunterAnimal`, `AlphaHunterAnimal`, `Hunger` | ML-Agents policies, hunger, eating and death |
| Time | `TimeManager`, `LightingManager`, `WinterHandler` | Day/night, seasons, loss condition |

## Design notes

- **Singletons.** The managers are scene singletons (a static `Instance` set in `Awake`). Cross-system calls go through `X.Instance`.
- **Terrain drives population.** The coupling from tiles to animals is one call: `TileChanger` calls `AnimalManager.SpawnAnimals()` after each tile change, and `AnimalManager` reads the counts from `TileManager`.
- **Data-driven tuning.** Prices and spawn thresholds are ScriptableObject assets, so they can be balanced without touching code.
- **Policies are assets.** Each species prefab references an exported `.onnx` policy in its *Behavior Parameters*. The behavior type is `Default`, so without a trainer connected the agents run inference with the assigned policy. Training needs the Editor and the Python trainer (see [Training](Training)).
- **Two arenas.** The game map is the hex grid, and the training arena (`TrainingMap`) is a separate bounded arena with its own `FoodManager` and episode logic.
