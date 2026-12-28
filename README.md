# MiniPLE — Experiments 1–7

This repository contains the source code and results for seven MiniPLE experiments investigating architectural modifications and training strategies.

Each experiment has its own directory to avoid collisions between files such as `model.py`, `train.py`, and `sampled_softmax.py`.

## Repository Structure

```text
MiniPLE_Experiments/
├── 01_original_wide_shallow_160m/
│   ├── code/
│   └── results/
├── 02_deep_narrow_original_budget_146m/
│   ├── code/
│   └── results/
├── 03_deep_narrow_160m_github_baseline/
│   ├── code/
│   └── results/
├── 04_deep_narrow_cosine_146m/
│   ├── code/
│   └── results/
├── 05_deep_narrow_cosine_160m/
│   ├── code/
│   └── results/
├── 06_depth_scaled_deep_narrow_160m/
│   ├── code/
│   └── results/
├── 07_deep_narrow_cosine_to_zero_160m/
│   ├── code/
│   └── results/
└── README.md
```

### `code/` — Experiment Implementation

Contains the experiment-specific source files, including:

- `model.py` — Model architecture and configuration.
- `train.py` — Training pipeline, optimization, and scheduling.
- `sampled_softmax.py` — Sampled-softmax implementation, where applicable.
- `launch_*.sh` — Scripts used to launch training.
- Additional configuration, testing, and parameter-counting utilities.

These files represent experiment-specific modifications to the original MiniPLE project.

### `results/` — Experimental Results

Contains the recorded training metrics and, where available, zero-shot benchmark evaluation results.

**Training metrics (Experiments 1–7)**

Each experiment includes its training log, recording metrics such as training loss, validation cross-entropy, and training progress.

**Extended evaluation (Experiments 1 and 3 only)**

Experiments 1 and 3 additionally contain zero-shot evaluations of their final checkpoints on:

- HellaSwag
- PIQA
- ARC-Easy
- ARC-Challenge

Their `results/` directories include:

| File | Description |
|---|---|
| `all_results.json` | Detailed zero-shot evaluation results, model configuration, and evaluation metadata |
| `benchmark_metrics.csv` | Benchmark metrics in CSV format |
| `benchmark_summary.csv` | Summary of benchmark performance |
| `benchmark_acc.png` | Raw accuracy visualization |
| `benchmark_acc_norm.png` | Length-normalized accuracy visualization |

**Experiments 2, 4, 5, 6, and 7 contain training metrics only.** Their results should not be interpreted as zero-shot benchmark evaluations.

Training and validation cross-entropy measure next-token prediction performance, whereas zero-shot benchmarks evaluate downstream task performance without additional fine-tuning.

## Experiment Matrix

| # | Folder | Architecture | Parameters | Training recipe / purpose |
|---|---|---|---:|---|
| 1 | `01_original_wide_shallow_160m` | 18×640, FFN 3648 | 159,767,056 | Original wide-shallow geometry, repository-baseline training recipe |
| 2 | `02_deep_narrow_original_budget_146m` | 24×576, FFN 1920 | 146,225,496 | Deep-narrow architecture at the original parameter budget |
| 3 | `03_deep_narrow_160m_github_baseline` | 24×576, FFN 2432 | 160,381,272 | Repository-baseline sampled softmax and WSD learning-rate schedule |
| 4 | `04_deep_narrow_cosine_146m` | 24×576, FFN 1920 | 146,225,496 | Deep-narrow architecture with modified sampled softmax and cosine annealing |
| 5 | `05_deep_narrow_cosine_160m` | 24×576, FFN 2432 | 160,381,272 | Enlarged deep-narrow architecture with modified sampled softmax and cosine annealing |
| 6 | `06_depth_scaled_deep_narrow_160m` | 24×576, FFN 2432 | 160,381,272 | Experiment 3 with progressive residual scaling |
| 7 | `07_deep_narrow_cosine_to_zero_160m` | 24×576, FFN 2432 | 160,381,272 | Deep-narrow architecture with modified sampled softmax and cosine annealing to zero |

## Key Experimental Comparisons

- **Experiment 3 vs. 1:** Deep-narrow versus wide-shallow architectures at approximately matched 160M parameter budgets, using the same repository-baseline training recipe.
- **Experiment 3 vs. 6:** Effect of progressive residual scaling, using the fixed rule \(1/\sqrt{l}\), where \(l\) is the one-based layer index.
- **Experiment 3 vs. 2:** Effect of increasing FFN width and total parameter count within the same deep-narrow architecture and training recipe.
- **Experiment 2 vs. 4:** Effect of changing the training recipe while keeping the 146M deep-narrow architecture fixed.
- **Experiment 3 vs. 5:** Effect of changing the training recipe while keeping the 160M deep-narrow architecture fixed.
- **Experiment 5 vs. 7:** Effect of changing the cosine learning-rate floor from 10% of peak to zero, with the same architecture and initial sampled-softmax candidate count.

Note that some training-recipe comparisons change both the learning-rate and sampled-softmax schedules. Consequently, performance differences cannot necessarily be attributed to either modification individually.

## Shared Project Dependencies

These directories contain experiment-specific source overlays rather than fully standalone Python environments.

They require the common MiniPLE project and prepared training data, including support modules such as:

- `muon.py`
- `attention_sinks.py`
- `data_progress.py`
- `validation_reference.py`

The original training environment also expects prepared data under `/root/miniple/data`.

The `sampled_softmax.py` implementation is included in experiment directories where required.

**Important:** Do not combine source files from different experiment directories without explicitly selecting the intended experiment. Each directory represents a distinct training configuration.
