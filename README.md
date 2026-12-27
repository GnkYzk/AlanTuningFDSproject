# MiniPLE — Experiments 1–7 source archive

This archive contains the final source overlays for seven MiniPLE experiments.
Each experiment has its own directory to avoid collisions between files named
`model.py`, `train.py`, and `sampled_softmax.py`.

## Experiment matrix

| # | Folder | Architecture | Parameters | Training recipe / purpose |
|---|---|---|---:|---|
| 1 | `01_original_wide_shallow_160m` | 18x640, FFN 3648 | 159,767,056 | Original wide-shallow geometry, same repository-baseline recipe |
| 2 | `02_deep_narrow_original_budget_146m` | 24x576, FFN 1920 | 146,225,496 | Deep-narrow at original parameter budget |
| 3 | `03_deep_narrow_160m_github_baseline` | 24x576, FFN 2432 | 160,381,272 | GitHub-main PR#360 softmax and warmup/stable/linear LR baseline |
| 4 | `04_deep_narrow_cosine_146m` | 24x576, FFN 1920 | 146,225,496 | Earlier dense baseline with the custom sampled-softmax/cosine trainer |
| 5 | `05_deep_narrow_cosine_160m` | 24x576, FFN 2432 | 160,381,272 | Enlarged deep-narrow, custom candidate schedule/cosine trainer |
| 6 | `06_depth_scaled_deep_narrow_160m` | 24x576, FFN 2432 | 160,381,272 | Experiment 3 plus fixed residual scale 1/sqrt(layer_index+1) |
| 7 | `07_deep_narrow_cosine_to_zero_160m` | 24x576, FFN 2432 | 160,381,272 | Experiment 3 recipe with the custom sampled-softmax/cosine trainer that reaches 0|


## Key controlled comparisons

- **Experiment 3 vs 1:** deep/narrow versus wide/shallow at approximately matched 160M parameters, with the same repository-baseline training recipe.
- **Experiment 3 vs 6:** effect of the fixed progressive depth-dependent residual scaling rule.
- **Experiment 3 vs 2:** effect of FFN width/parameter budget within the same deep-narrow architecture and same repository-baseline training recipe.
- **Experiment 1 vs 4:** same original-budget deep-narrow design, but different training recipes; use this to study schedule/softmax changes rather than architecture.
- **Experiment 3 vs 7:** same original-budget deep-narrow design, but different training recipes; use this to study schedule differences between WSD and Cosine Decay to zero.

## Shared project dependencies

These are experiment-specific overlays, not fully standalone Python environments.
They expect the common MiniPLE project and prepared data to remain available,
including project support modules such as `muon.py`, `attention_sinks.py`,
`data_progress.py`, and `validation_reference.py`, plus `/root/miniple/data`.
`sampled_softmax.py` is included inside the experiment folders that need it.

Do not copy files from different experiment folders into the same active project
without first choosing the intended experiment.