# Experiments

Organise each experiment so that its configuration, execution procedure, metrics, and generated artefacts can be recovered.

Suggested layout:

```text
experiments/
  baseline/
  memory_ablation/
  transfer/
  interference/
```

Avoid mixing exploratory runs with confirmatory comparisons. Record code commit, configuration, seed, game/task identifiers, and runtime for each run.
