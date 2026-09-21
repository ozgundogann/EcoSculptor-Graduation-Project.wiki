# Results

Learning curves from the last complete three-agent training run, **`Final_1.3`** (2 million steps per behavior, configuration on [Training](Training)).

> **Scope of these results.** `Final_1.3` is the only complete three-agent log that survives. The models deployed in the game (`Assets/Trainings/4.0`) come from a later run whose logs were not kept, and that run used a larger ray sensor (205 / 164 / 205 inputs instead of 124 / 44 / 44) and a deeper network (2 × 256 instead of 1 × 256). The curves below therefore show how the training setup behaved, not the exact learning history of the deployed policies. The deployed behavior is shown in the [gameplay video](https://youtu.be/ViMa-MOm5ZM).

## 1. Cumulative reward

![Mean cumulative reward per episode for the three agents in run Final_1.3](images/training-reward-final-1-3.svg)

Each point is the mean episode return over a 50 000-step window, as logged by ML-Agents under `Environment/Cumulative Reward`.

| Agent | First 5 windows (0–250k steps) | Last 10 windows (1.5M–2M steps) | Best single window |
|---|---|---|---|
| Prey | −5.84 | **9.77** ± 1.62 | 12.74 at 1.75M |
| Hunter | −0.72 | 0.20 ± 0.41 | 1.24 at 1.95M |
| Alpha hunter | 0.56 | 2.63 ± 0.58 | 4.08 at 1.15M |

(± is the standard deviation of the window means, not a confidence interval.)

**What the curves show**

- **Prey learn clearly.** The return rises from about −7 to about +10, then plateaus between roughly 7 and 13 over the last 500k steps.
- **The alpha hunter improves early and then plateaus.** It reaches about 3 by roughly 0.7M steps and stays between roughly 1.5 and 4 afterwards.
- **The wolf/tiger policy shows no clear improvement.** Its mean return stays between about −1.7 and +1.3 for the whole run. Its return is the sum of +6 per catch and penalties (−5 when the prey eat all the food, −5 on timeout, −10 on boundary contact), so a mean near zero says these terms balance out. It does not show that the hunter learned an effective chase.

## 2. Episode length

![Mean episode length in steps for run Final_1.3](images/training-episode-length-final-1-3.svg)

Mean episode length (in agent steps) rises from about 84 in the first 250k steps to about 180 over the last 500k steps. Episodes end on the events listed on [Agents and Environment](Agents-and-Environment) (catches, all food eaten, boundary contact, timeout). Longer episodes are therefore consistent with agents avoiding early terminations such as boundary contact, but the logs do not record *which* event ended an episode, so this is an interpretation and not a measurement.

The prey and hunter series are identical and the alpha series differs by at most 8 steps. This is expected, since the three agents share one environment and most termination events end the episode for all of them.

## 3. Policy entropy

Policy entropy falls only slightly over training (prey 1.42 → 1.26, hunter 1.42 → 1.35, alpha 1.42 → 1.36), so the policies remained fairly stochastic at 2M steps. The prey policy became the most deterministic, consistent with it being the one that learned most.

## 4. Recorded checkpoints

`run_logs/training_status.json` stores a mean reward for each saved checkpoint:

| Step | Prey | Hunter | Alpha hunter |
|---|---|---|---|
| ~500 000 | 6.25 | −3.50 | 4.27 |
| ~1 000 000 | 3.14 | 1.22 | 7.50 |
| ~1 500 000 | 6.37 | 0.43 | 2.42 |
| ~2 000 000 | 12.14 | 5.71 | 4.08 |
| final (2 000 166 / 2 002 086) | 11.88 | 3.13 | 3.10 |

These values are not aggregated the same way as the TensorBoard windows and are noisier (for example, the hunter shows 5.71 at 2M in this table but stays near 0 in the curve). Use the TensorBoard curves as the primary evidence and this table only to identify which checkpoint file belongs to which step.

## 5. Threats to validity

- **Single run, single random seed.** There are no repeated runs and no confidence intervals.
- **Non-stationary opponents.** All three policies learn together, so each curve depends on the others and cannot be compared to a stationary baseline.
- **Shaped reward.** The return mixes several terms (food, catches, penalties, timeout) and is not logged per term.
- **No held-out evaluation.** All numbers are training returns in the training arena. There is no evaluation of the policies on the hex-tile game map or of ecosystem-level outcomes such as population stability.

## 6. Reproducing the figures

The event files are in `results/Final_1.3/<Behavior>/events.out.tfevents.*`:

```
tensorboard --logdir results/Final_1.3
```

The figures on this page were generated directly from those files (scalars `Environment/Cumulative Reward` and `Environment/Episode Length`).
