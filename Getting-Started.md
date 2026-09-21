# Getting Started

## Requirements

| | |
|---|---|
| Unity Editor | **2021.3.16f1** (the version used during development) |
| Render pipeline | Universal RP 12.1.8 (restored automatically) |
| ML-Agents package | `com.unity.ml-agents` 2.0.1 (restored automatically) |
| Disk | About 270 MB of assets (about 80 MB to download, mostly third-party art packs). Unity's `Library` folder adds more after the first import. |
| Python (training only) | A version supported by `mlagents` 0.30.0 (3.8–3.10) |

## Open and play

1. Clone the repository:

   ```
   git clone https://github.com/ozgundogann/EcoSculptor-Graduation-Project.git
   ```

2. In Unity Hub choose **Add project from disk**, select the folder and open it with Unity 2021.3.16f1. The first import takes a while, and Unity restores the packages listed in `Packages/manifest.json`.
3. Open `Assets/Scenes/Main Menu.unity` and press **Play**.
4. Choose **New Game**. This loads `Main Scene` (build index 1).

The animals run their trained policies (`Assets/Trainings/4.0`) without any trainer or Python installation.

Controls are listed on [Gameplay and Ecosystem Design](Gameplay-and-Ecosystem-Design#controls). If you only want to see the game, the [gameplay video](https://youtu.be/ViMa-MOm5ZM) shows a full session.

## Repository layout

| Path | Contents |
|---|---|
| `Assets/Scripts/` | Game and agent code, grouped by subsystem (`Animals`, `Tiles`, `Managers`, `Economy`, `Camera`, `Day&Night Cycle`) |
| `Assets/Prefabs/Animals/` | Species prefabs with their Behavior Parameters and ray sensors |
| `Assets/Scenes/` | `Main Menu`, `Main Scene` (the game), `Ege 2` (contains the training arena) and a few utility scenes |
| `Assets/Trainings/` | Exported `.onnx` policies. `4.0` is the deployed set. See [Training](Training#5-model-archive-assetstrainings). |
| `results/` | ML-Agents run output: checkpoints, configuration, TensorBoard event files |
| `MultiTraining.yaml` | A trainer configuration (2 × 512 network); not the one used for `Final_1.3` |
| `Assets/AssetPacks/` | Third-party meshes, skyboxes and textures |

## Train or retrain

See [Training, section 6](Training#6-reproducing-a-run). Two things to know before starting:

- The reward and episode-end calls of the training setup are preserved as **commented-out blocks** in the agent scripts and must be restored first.
- The current prefab sensors produce 205 / 164 / 205 ray inputs. A policy trained with a different sensor layout will not load into them.
