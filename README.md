# 🧪 ml-experiments

**ML Experiment Logs, Configs & Results**

A structured repository for tracking machine learning experiments — training runs, inference benchmarks, and hardware evaluations. All experiments use reproducible configs with deterministic seeds.

## 📋 Structure

```
ml-experiments/
├── experiments/
│   ├── 2026-05_rocm_inference/
│   │   ├── config.yaml
│   │   ├── results.json
│   │   ├── notes.md
│   │   └── plots/
│   ├── 2026-05_quantization_impact/
│   │   ├── config.yaml
│   │   ├── results.json
│   │   └── notes.md
│   └── 2026-06_memory_profiling/
│       ├── config.yaml
│       └── notes.md
├── templates/
│   ├── config_template.yaml
│   └── notes_template.md
├── scripts/
│   ├── run_experiment.py
│   ├── collect_results.py
│   └── plot_comparison.py
└── README.md
```

## 🔬 Active Experiments

| ID | Experiment | Status | Hardware |
|----|-----------|--------|----------|
| exp-001 | ROCm inference throughput (LLaMA-3.1-8B) | 🔄 In progress | AMD Instinct MI210 |
| exp-002 | Quantization impact on ROCm (FP16/INT8/AWQ) | 📝 Planned | AMD Instinct MI210 |
| exp-003 | Memory bandwidth profiling (roofline) | 📝 Planned | AMD Instinct MI250 |

## 🛠 Usage

```bash
# Create new experiment from template
cp -r templates/ experiments/2026-06_new_experiment/
# Edit config.yaml with experiment parameters

# Run experiment
python scripts/run_experiment.py --exp experiments/2026-05_rocm_inference/

# Collect & compare results
python scripts/collect_results.py --dir experiments/
python scripts/plot_comparison.py --ids exp-001,exp-002
```

## 📐 Config Format

```yaml
experiment:
  name: "ROCm LLM Inference - LLaMA-3.1-8B"
  id: "exp-001"
  date: "2026-05-20"

model:
  name: "meta-llama/Llama-3.1-8B"
  dtype: "float16"
  quantization: null

hardware:
  gpu: "AMD Instinct MI210"
  vram: "64 GB"
  driver: "ROCm 6.2"

benchmark:
  batch_sizes: [1, 4, 8, 16, 32]
  input_lengths: [128, 512, 1024, 2048]
  max_new_tokens: 256
  iterations: 10
  warmup: 3
```

## 📄 License

MIT License
