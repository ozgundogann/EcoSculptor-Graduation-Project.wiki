# Limitations and Future Work

A frank list of what this project does not do or cannot show, and what a follow-up should address.

## Limitations

### Learning

1. **The hunter policy did not visibly improve.** In the only complete three-agent log, the wolf/tiger return stays near zero for the whole run (see [Results](Results)). Prey and the alpha hunter learned; the weakest hunter did not clearly learn.
2. **The deployed models have no training record.** The models in `Assets/Trainings/4.0` come from a run whose logs and configuration were not kept. The hidden-layer size can be recovered from the ONNX files, but hyperparameters, step count and reward curves cannot.
3. **The logged run differs from the deployed setup.** `Final_1.3` used a smaller ray sensor and a shallower network than `4.0`, so its curves are indicative, not exact.
4. **Single run, single seed.** No repeated runs, no confidence intervals and no ablations (for example ray sensor only vs ray sensor + position).
5. **No evaluation outside training.** There is no measurement of policy quality on the hex-tile game map, and none of ecosystem-level outcomes such as population stability over time.
6. **Position observation may not transfer.** Agents observe `localPosition`. During training this is the position inside a bounded arena (about ±20 units). In the game, animals are instantiated under `AnimalManager`, so the same feature has a different meaning and range. Whether the policies depend on it, and how they behave when it shifts, has not been tested.
7. **Reward code is not in the runnable source.** The reward and episode-end calls exist only as commented blocks, so the committed code does not reproduce the training without restoring them (see [Training](Training)). One reward, the 80 s timeout penalty in `FoodManager`, is live code.
8. **Reward terms are not logged separately**, so a return cannot be split into "food", "catch" and "penalty" contributions.

### Game

- **Planned mechanics not implemented.** The original design also described natural disasters, "miracle" abilities and placing animals or food by hand. None of these exist in the current code.
- **No save / load code was found** in the scripts (a `PlayerPrefs` line for essence is commented out).
- **Loss condition is minimal.** The game only ends when the animal population reaches zero, after having reached three.
- **Unused data.** `EatingPriceCatalog` and `DeathPriceCatalog` are defined but never read by gameplay code. Every kill or meal pays a fixed 100 essence from the prefab.
- **Manual testing only.** There are no automated tests. The original course test plan (see [Archive](Archive)) covered menus, buttons and camera, not animal behavior.

## Future work

- **Restore and document the training-time environment** as a scene or build flag, so the reward code runs without editing source.
- **Re-run training with a fixed, recorded configuration**, multiple seeds, per-term reward logging, and keep TensorBoard logs together with the exported model.
- **Ablate the observation space** (ray sensor only, position removed or made global, additional tags) and the network size.
- **Evaluate on the game map** with population statistics (species counts over time, extinction rate, time to collapse) under scripted terrain.
- **Improve the weakest-hunter policy**: reward shaping for approach behavior, curriculum on arena size or prey speed, or separate policies for wolf and tiger.
- **Consider self-play or population-based training** to reduce the instability of three co-adapting policies.
- **Implement the unbuilt mechanics** (disasters, abilities, save/load) or remove them from the design.
