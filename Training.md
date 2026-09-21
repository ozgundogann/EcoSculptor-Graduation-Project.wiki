# Training

How the three policies were trained, which configurations were used, and how to repeat a run. The problem definition (observations, actions, rewards) is on [Agents and Environment](Agents-and-Environment). Curves and numbers are on [Results](Results).

## 1. Method

The agents are trained with **Proximal Policy Optimization (PPO)** from the Unity ML-Agents Toolkit. Each of the three behaviors (`Preyanimal`, `Hunteranimal`, `Alphahunteranimal`) has its own actor and critic network. The three are trained **at the same time in one shared arena**, so each policy is learning against policies that are still changing.

## 2. Software versions

| Component | Version | Source |
|---|---|---|
| Unity Editor | 2021.3.16f1 | `ProjectSettings/ProjectVersion.txt` at the submitted commit |
| ML-Agents Unity package | `com.unity.ml-agents` 2.0.1 | `Packages/manifest.json` at the submitted commit |
| ML-Agents Python trainer | `mlagents` 0.30.0 | `results/Final_1.0/run_logs/training_status.json` |
| PyTorch | 2.2.2 (CPU) | same file |
| Machine | Windows desktop, CPU only | event-file host name, Windows paths and the `+cpu` PyTorch build |

## 3. Hyperparameters (logged run `Final_1.3`)

This is the configuration ML-Agents wrote to `results/Final_1.3/configuration.yaml`, identical for all three behaviors unless noted.

| Hyperparameter | Value |
|---|---|
| Algorithm | PPO |
| Batch size / buffer size | 1024 / 10 240 |
| Learning rate | 3 × 10⁻⁴, linear decay |
| β (entropy) / ε (clip) | 0.005 / 0.2, both linearly decayed |
| λ (GAE) | 0.95 |
| Epochs per update | 3 |
| Discount γ | 0.9 |
| Network | 1 hidden layer × 256 units, no input normalisation |
| Time horizon | 256 (prey, hunter), 128 (alpha hunter) |
| Total steps | 2 000 000 per behavior |
| Checkpoint interval / kept | every 500 000 steps / 5 |
| Summary frequency | every 50 000 steps |
| Reward signals | extrinsic only |
| Environments | 1 (`num_envs: 1`), Unity time scale 20 |
| Seed | random (`seed: -1`) |
| Memory / self-play / imitation / curriculum | none |

The file `MultiTraining.yaml` in the repository root is a **different** configuration (2 hidden layers × 512 units, time horizon 512, `normalize: false`). See section 5 for which models it belongs to.

## 4. Training history

Dates are taken from the TensorBoard event files (UTC).

| Run | Date | Behaviors | Notes |
|---|---|---|---|
| `=NewBrain3` | 2024-04-08 | `Newanimal` (single agent) | First experiment: 128 × 2 network, γ = 0.99, about 343 000 steps |
| `MultiTraining1` | 2024-04-11 | `Newanimal`, `Hunter Animal` | First two-agent run, about 950 000 steps recorded |
| `Final_1.0` | 2024-05-22 | 3 behaviors | Configuration only; no event log survives |
| `Final_1.1` | 2024-05-22 | 3 behaviors | Stopped after 2 283 steps, no summary points |
| `Final_1.2` | 2024-05-22 | 3 behaviors | Stopped after about 520 000 steps |
| **`Final_1.3`** | 2024-05-22 | 3 behaviors | **Full 2 M-step run, the only complete three-agent log** |

`Final_1.0` to `Final_1.3` share an identical configuration, and only the run id differs. The run directories hold the checkpoints (`.pt` and `.onnx`), `configuration.yaml`, `run_logs/training_status.json` and the TensorBoard event files.

## 5. Model archive (`Assets/Trainings`)

The exported policies in `Assets/Trainings` were inspected directly, using the input tensor shapes and the number of weights stored in each ONNX file. The hidden width and depth below are **recovered from the weight count** with the formula `X·H + H + (L−1)(H²+H) + 3H + 8`, where X is the total input size, H the hidden units and L the layers. This formula reproduces the weight count of **all 34 exported models exactly**, and it agrees with the recorded configuration wherever one survives (`=NewBrain3`, `Final_1.x`). It is an inference, not a log.

| Model folder | Ray inputs (Prey / Hunter / Alpha) | Hidden units × layers | Comment |
|---|---|---|---|
| `final` | 124 / 44 / 44 | 256 × 1 | Same network shapes as `results/Final_1.x` |
| `Final 2.0`, `Final3.3` | 164 / 164 / 205 | 256 × 1 | Larger ray sensor |
| `Final 2.1(en son yapilan)`, `Final3.1` | 164 / 164 / 205 | 512 × 2 | Matches `MultiTraining.yaml` |
| **`4.0`** | **205 / 164 / 205** | **256 × 2** | **Deployed in all prefabs.** Input sizes match the current prefab sensors. The training log and configuration of this run are not preserved. |
| `MultiTraining2`, `MultiTrainingResults` | 155 (`Newanimal`) / 124 (`Hunter Animal`) | 256 × 1 | Earlier two-agent models |

The prey model grows from 164 to 205 ray inputs between `Final3.x` and `4.0`, which is consistent with one additional detectable tag on the prey sensor (`GrassArea`).

**Which model the game uses.** `4.0` is the latest model set, and all five species prefabs reference it.

## 6. Reproducing a run

1. Install a Python version supported by `mlagents` 0.30.0 (3.8–3.10) and then:

   ```
   pip install mlagents==0.30.0
   ```

2. Open the project in Unity 2021.3.16f1 and load the scene `Assets/Scenes/Ege 2.unity`, which contains the `TrainingMap` arena.
3. Restore the training-time reward calls (the commented blocks in `PreyAnimal.cs`, `HunterAnimal.cs`, `AlphaHunterAnimal.cs`, and the `OnEpisodeBegin` overrides), as described on [Agents and Environment](Agents-and-Environment).
4. Start the trainer with the logged configuration, then press **Play** in the Editor:

   ```
   mlagents-learn results/Final_1.3/configuration.yaml --run-id=MyRun
   ```

5. Watch progress:

   ```
   tensorboard --logdir results
   ```

The trained policy is written to `results/MyRun/<Behavior>.onnx`. Copy it into `Assets/Trainings/` and assign it to the prefab's *Behavior Parameters → Model*.

The ray sensors of the current prefabs are the `4.0` sensors (205 / 164 / 205 inputs). A policy trained with the `Final_1.3` sensors expects smaller inputs (124 / 44 / 44) and will not load into the current prefabs unless the sensors are changed to match.
