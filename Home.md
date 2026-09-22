# EcoSculptor

**A god-view ecosystem simulation in which reinforcement-learning animals react to the terrain the player builds.**

▶ [Watch the gameplay video](https://youtu.be/ViMa-MOm5ZM)

## Abstract

EcoSculptor is a single-player simulation game built in Unity. The player reshapes a hex-tile world (rivers, grass, sand, dirt, stone) and, through the terrain, decides which animals can live there. The animals are not scripted. Three food-chain roles (prey, hunter, alpha hunter) are controlled by neural-network policies trained with Proximal Policy Optimization in the Unity ML-Agents Toolkit. Each policy senses the world through a 3D ray-perception sensor and its own position, and acts through two continuous controls (turn and move). The three policies are trained together in one arena with a shared episode structure. This wiki documents the game design, the learning problem, the training setup and its results, and what remains unfinished.

The project was developed as a two-semester graduation project (CENG 407/408, Çankaya University, 2023–2024).

## Key facts

| | |
|---|---|
| Engine | Unity 2021.3.16f1, URP |
| Learning | Unity ML-Agents 2.0.1 (Unity) and 0.30.0 (Python), PPO |
| Policies | 3: `Preyanimal`, `Hunteranimal`, `Alphahunteranimal` |
| Species | 5 (deer, horse, wolf, tiger, bear) sharing the 3 policies |
| Deployed policy inputs | 208 / 167 / 208 (ray perception + 3-float position) |
| Actions | 2 continuous (turn, forward) |
| Deployed models | `Assets/Trainings/4.0` |
| Logged full training run | `Final_1.3`, 2 M steps per behavior |

## Where to start

| If you want to… | Read |
|---|---|
| Understand the game | [Gameplay and Ecosystem Design](Gameplay-and-Ecosystem-Design) |
| See how the code is organised | [System Architecture](System-Architecture) |
| Understand what the agents see, do and are rewarded for | [Agents and Environment](Agents-and-Environment) |
| See how they were trained | [Training](Training) |
| See how well training went | [Results](Results) |
| Know what is missing or unverified | [Limitations and Future Work](Limitations-and-Future-Work) |
| Run the game or retrain | [Getting Started](Getting-Started) |
| Find the team and credits | [Team and Credits](Team-and-Credits) |
| Read the original course documents | [Archive](Archive) |

## Summary of findings

- The **prey** policy learned a clear improvement (mean return from about −7 to about +10 over 2 M steps).
- The **alpha hunter** improved early and then plateaued near +3.
- The **wolf/tiger** policy showed no clear improvement in the logged run.
- The training logs of the *deployed* models were not preserved, so the reported curves come from the last complete logged run, which used a smaller sensor and a shallower network.

Details and caveats are on [Results](Results) and [Limitations and Future Work](Limitations-and-Future-Work).
