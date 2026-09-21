# Agents and Environment

This page specifies the learning problem: which agents exist, what each one observes, what it can do, what it is rewarded for, and how an episode is set up. For how the policies were trained and how well they did, see [Training](Training) and [Results](Results).

## 1. Agents

EcoSculptor has three trained policies. Each is an ML-Agents `Agent` subclass with its own *behavior name*, so each species group learns a separate network.

| Behavior name | Class | Species (prefabs) | Role in the food chain |
|---|---|---|---|
| `Preyanimal` | `PreyAnimal` | Deer, Horse | Eats food ("nectar"), hunted by the others |
| `Hunteranimal` | `HunterAnimal` | Wolf, Tiger | Hunts prey |
| `Alphahunteranimal` | `AlphaHunterAnimal` | Bear | Hunts prey **and** hunters |

Species that share a behavior name share one policy. Deer and Horse use the same `Preyanimal` network, and Wolf and Tiger share `Hunteranimal`. Only the movement speeds differ per prefab.

| Species | Move speed | Turn speed |
|---|---|---|
| Deer, Horse | 8 | 6 |
| Wolf, Tiger | 7 | 6 |
| Bear | 6 | 6 |

## 2. Observation space

Every agent receives two observations, in this order (the order in which the exported ONNX models expect them):

1. **`obs_0`: ray perception.** A `RayPerceptionSensorComponent3D` (`RaysForward`) on the prefab.
2. **`obs_1`: position.** A single vector observation, `transform.localPosition` (3 floats).

### Ray sensor

For each ray ML-Agents emits one value per detectable tag (a one-hot "what did I hit"), one "nothing hit" flag and the normalised hit distance, so **(tags + 2) values per ray**.

| Setting | Prey | Hunter | Alpha hunter |
|---|---|---|---|
| Detectable tags | `nectar`, `boundary`, `GrassArea` | `Agent`, `boundary` | `Agent`, `boundary`, `Hunter` |
| Rays per direction | 20 (41 rays in total) | 20 (41) | 20 (41) |
| Ray spread | ±120° | ±120° | ±100° |
| Ray length | 35 | 35 | 35 |
| Sphere-cast radius | 0.1 | 0.1 | 0.1 |
| Values per ray | 5 | 4 | 5 |
| **`obs_0` size** | **205** | **164** | **205** |

The tag `Agent` marks prey bodies, and `Hunter` marks wolves and tigers. Food objects carry the tag `nectar`.

### Total input size

| Behavior | `obs_0` (rays) | `obs_1` (position) | **Total inputs** |
|---|---|---|---|
| `Preyanimal` | 205 | 3 | **208** |
| `Hunteranimal` | 164 | 3 | **167** |
| `Alphahunteranimal` | 205 | 3 | **208** |

These sizes are read from the prefabs **and** cross-checked against the input shapes stored in the deployed models (`Assets/Trainings/4.0/*.onnx`). Both agree.

> The position observation is `localPosition`, i.e. relative to the agent's parent object. It is not a global map coordinate. See [Limitations and Future Work](Limitations-and-Future-Work).

## 3. Action space

All three agents use the same **2 continuous actions** (no discrete branches):

| Index | Meaning | Effect |
|---|---|---|
| 0 | Turn | `transform.Rotate(0, a₀ · rotateSpeed, 0)` |
| 1 | Forward | Sets the rigid-body velocity to `forward · a₁ · moveSpeed · Δt · 50`. Negative values are ignored, so agents **cannot reverse**. |

The decision period is 5, with actions applied between decisions (`TakeActionsBetweenDecisions`). The behavior type is `Default`, so an agent trains when a trainer is attached and otherwise runs its exported `.onnx` policy. Prey also has a `Heuristic` mapping to the keyboard axes for manual testing.

## 4. Survival mechanics that shape behavior

These rules are part of the environment, not of the reward:

- **Hunger.** Each animal starts with 90 hunger and loses 1 per second. At 0 it dies.
- **Eating.** Eating (prey: food; hunters: prey; bear: prey or hunters) resets hunger and makes the animal *not hungry* for 60 s, during which it ignores food and prey.
- **Being caught.** A prey that a hunter touches while the hunter is hungry is killed. The hunter plays an attack animation and then consumes it. A bear can kill hunters in the same way.
- **Player economy.** Every kill or meal pays the player 100 *elemental essence* in the game (see [Gameplay and Ecosystem Design](Gameplay-and-Ecosystem-Design)). This is not a learning signal.

## 5. Reward design

Rewards are defined in the agents' collision handlers and in the arena's `FoodManager`. All reward values are extrinsic (`gamma = 0.9`, `strength = 1.0`). The event-driven `AddReward` / `EndEpisode` calls remain in the source as commented-out blocks. They are the training-time reward design, kept out of the game build. The timeout in the last row is live code.

| Event | Reward to the acting agent | Effect on others | Ends episode |
|---|---|---|---|
| Prey eats a food item | **+5** | none | no |
| Prey has eaten **all** food (6 items) | **+15** extra | Hunter **−5**, Alpha **−5** | yes, for all three |
| Hunter catches a prey | **+6** | Prey **−5** | yes, for all three |
| Alpha catches a prey | **+5** | Prey **−5** | yes, for prey and hunter |
| Alpha catches a hunter | **+5** | Hunter **−5** | yes, for prey and hunter |
| Hunter enters a `RewardArea` | **+3** | none | no |
| Alpha enters a `RewardArea` | **+2** | none | no |
| Any agent touches a `boundary` | **−10** | none | yes, for all three |
| Episode timeout (80 s) | **−5** for each of the three | none | yes, for all three |

Notes:

- The three agents are coupled through **shared episode termination**: when one of the events above fires, the episode ends for all of them, and each agent's return is decided partly by the others' behavior.
- A prey reward of `+5` for entering a `GrassArea` also exists in the source, in a separately disabled block.
- The scalar logs do not break rewards down per event, so a learning curve cannot be decomposed back into these terms.

## 6. Training arena

Training happens in `TrainingMap` (`Assets/Scripts/Animals/TrainingMap.prefab`, used by the scene `Ege 2`), a bounded arena with hills, four boundary walls and a food plane. It is not the hex-tile game map. Agents and food spawn within ±20 units of the arena origin.

| Parameter | Value |
|---|---|
| Food items per episode | 6, placed uniformly in [−20, 20]² with a best-effort 5-unit minimum spacing |
| Agent spawn | uniform in [−20, 20]² at episode start (from the training-time `OnEpisodeBegin`, kept as a comment) |
| Episode timeout | 80 s of simulated time |
| Agents in the arena | one prey, one hunter, one alpha hunter |
| Engine time scale during training | 20× |

The three policies are trained **simultaneously in one environment**, competitively but without self-play or a curriculum (`self_play: null`, `environment_parameters: null`).
