# Shallow 160M — Training and Evaluation Results

This folder contains the training and zero-shot evaluation results for the **shallow 160M MiniPLE model (E4)**, which uses 18 Transformer layers and approximately 160M parameters.

### Training Metrics

**`shallow_160_original.jsonl`**

Contains the metrics recorded during training, including training loss, validation cross-entropy, and learning progress over the 3-billion-token training run.

### Zero-Shot Evaluation Metrics

**`all_results.json`**

Contains the final checkpoint's evaluation results on four zero-shot benchmarks: HellaSwag, PIQA, ARC-Easy, and ARC-Challenge. It also includes model configuration, evaluation settings, and benchmark metadata.

**`benchmark_metrics.csv`** and **`benchmark_summary.csv`**

Provide the benchmark results in CSV format for easier analysis and comparison.

**`benchmark_acc.png`** and **`benchmark_acc_norm.png`**

Visualize benchmark accuracy and length-normalized accuracy, respectively.

### Important Distinction

Training metrics measure next-token prediction performance during training, while zero-shot benchmarks evaluate the final model on downstream tasks without additional fine-tuning.

These results should be interpreted separately.
