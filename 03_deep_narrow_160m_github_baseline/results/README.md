# Experiment 3 — Training and Evaluation Results

This folder contains the training and zero-shot evaluation results for **Experiment 3 (E3)**, our deep-narrow MiniPLE model with 24 layers and approximately 160M parameters.

### Training Metrics

**`deep_160_original.json`**

Contains the metrics recorded during training, including training loss, validation cross-entropy, and learning progress over the 3-billion-token training run.

### Zero-Shot Evaluation Metrics

**`all_results.json`**

Contains the final checkpoint's evaluation results on four zero-shot benchmarks: HellaSwag, PIQA, ARC-Easy, and ARC-Challenge. It also includes model configuration, evaluation settings, and benchmark metadata.

**`benchmark_metrics.csv`** and **`benchmark_summary.csv`**

Provide the benchmark results in CSV format for easier analysis and comparison.

**`benchmark_acc.webp`** and **`benchmark_acc_norm.webp`**

Visualize the benchmark accuracy and length-normalized accuracy, respectively.

### Important Distinction

Training metrics measure how well the model learns to predict the next token, while zero-shot benchmarks evaluate its performance on downstream tasks without additional fine-tuning.

The two sets of results should be interpreted separately.
