# Gameplay and Ecosystem Design

EcoSculptor is a single-player, god-view simulation. The player never controls an animal. They reshape the terrain, and the machine-learning agents (see [Agents and Environment](Agents-and-Environment)) react to it. A recorded play session is in the [gameplay video](https://youtu.be/ViMa-MOm5ZM).

## Core loop

1. The player spends **elemental essence** to replace hex tiles.
2. Tile counts change, and **spawn rules** decide which animals appear.
3. Animals search for food or prey using their learned policies.
4. Each meal or kill pays essence to the player, who spends it on more terrain.
5. The game is lost if the animal population collapses.

## Terrain

The world is a hex grid (`HexGrid`, `Hex`, `HexCoordinates`). Tiles come in 27 visual variants (`TileTypeEnum`: grass, forest and hill variants, water and island variants, sand and desert, stone and rocks, dirt, and 14 river pieces). For game rules they collapse into six tracked categories that `TileManager` counts: **grass, water, river, sand, dirt, stone**.

A tile is replaced with a click, and the price is looked up in the `Tile Price Catalog` asset:

| Catalog key | Price (essence) |
|---|---|
| Grass, Water, River | 25 |
| Sand, Rock, Dirt | 50 |

## Food

Food ("nectar") exists only on **grass tiles next to a river tile**. When a river is placed, neighboring grass tiles grow food. When a prey animal eats one, the food regrows. Placing rivers next to grass is therefore how the player supports the prey population.

## Animals and spawn rules

Animals are spawned automatically after every tile change, according to the `AnimalSpawnRules` asset:

| Animal | Spawns when | Threshold |
|---|---|---|
| Deer | river tile count is a multiple of | 2 |
| Horse | dirt tile count is a multiple of | 4 |
| Wolf | deer count is a multiple of | 4 |
| Tiger | sand tile count is a multiple of | 4 |
| Bear | at least one stone tile and at least 10 animals alive | 1 stone tile / 10 animals |

A further animal of a species is only added while the number of qualifying tiles per animal is above its threshold, so populations grow roughly in proportion to the terrain. For bears the check is stricter: an additional bear needs the total animal count to be a multiple of 10 × (bears already present) and more than one stone tile per bear. Deer and horse are prey (`Preyanimal`), wolf and tiger are hunters (`Hunteranimal`), and the bear is the alpha hunter (`Alphahunteranimal`).

## Survival and economy

- Every animal has 90 hunger and loses 1 per second. It dies at 0 and refills by eating, after which it ignores food for 60 s.
- Every meal or kill pays the player **100 essence**.
- Essence is the only currency. It is spent on terrain tiles.

## Time and seasons

- A **day** lasts 300 s. Directional light and the skybox blend through sunrise, day, sunset and night (`LightingManager`).
- Every 900 s the season flips between normal and **winter**. Winter swaps tile meshes to their snow variants in a random order with a drop-in animation (`WinterHandler`, `TileManager.HandleWinter`).

## Losing

The game tracks the animal count once it has reached three. If the population later drops to zero, the loss screen is shown (`TimeManager.LoseControl`).

## Controls

| Input | Action |
|---|---|
| Left click | Place the selected tile on the hovered hex |
| `W` `A` `S` `D` or moving the cursor to a screen edge | Pan the camera |
| `Q` / `E` | Rotate the camera |
| Right mouse button + drag | Rotate the camera |
| Mouse wheel | Zoom |
| `Space` / `L` | Developer shortcut: switch to winter / back to normal |
