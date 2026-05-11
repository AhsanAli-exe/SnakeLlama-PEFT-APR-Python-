# Snake-RepairLLaMA

**A LoRA-fine-tuned 7-billion-parameter open model for automated Python bug repair, competitive with proprietary cloud APIs at a fraction of the cost.**

This is the public artifact repository for our final-year project at FAST-NUCES Karachi, in which we reproduce and adapt the RepairLLaMA (Silva et al., 2024) recipe — originally developed for Java — to Python. The repo contains the trained adapter, the cleaned dataset description, the inference scripts for all four compared models, the docker-based plausibility harness, and the full benchmark results.

---

## Headline result

Snake-RepairLLaMA fine-tunes `codellama/CodeLlama-7b-hf` with a 16.8 MB LoRA adapter (4.19 M trainable parameters) on 89,553 single-function Python bug-fix pairs. We benchmark it against three baselines under identical inference protocol (10 candidates per bug, sampling at temperature 1.0).

| Model | Params | QuixBugs Top-10 EM | BugsInPy Top-10 EM | BugsInPy Plaus@10 (71-bug anchor) |
|---|---:|---:|---:|---:|
| Vanilla CodeLlama-7B (no fine-tune) | 7 B | 10.0% | 0.0% | 33.8% |
| Kimi Moonshot v1-8K (cloud API) | proprietary | **80.0%** | 10.6% | 33.8% |
| Google Gemini 2.5 Flash (cloud API) | proprietary | 75.0% | 12.4% | 40.8% |
| **Snake-RepairLLaMA (ours)** | **7 B** | **80.0%** | **14.3%** | **50.7%** |

Snake-RepairLLaMA ties Kimi for the top Top-10 Exact on QuixBugs and **leads BugsInPy plausibility by approximately 10 percentage points** over the next-best proprietary model on the 71-bug docker-reproducible anchor set. Vanilla CodeLlama with no adapter solves zero BugsInPy bugs by exact match at any K, isolating the contribution of fine-tuning.

Total cloud-compute spend across the entire project: **approximately fifty US dollars**.

---

## Why this repo exists

The original RepairLLaMA paper established a state-of-the-art APR fine-tuning recipe but evaluated only on Java. Python is the most widely used programming language in the world, and there was no public reproduction of the RepairLLaMA approach for Python before this work. This project produces:

1. The first Python adaptation of the RepairLLaMA IR4 / OR2 + LoRA recipe.
2. The largest cleaned Python APR dataset we are aware of (89,553 single-function bug-fix pairs from three sources, IR4/OR2 ready).
3. A trained adapter publicly hosted on Hugging Face: [`alisuleman525/snake-repairllama-7b-fim-run3`](https://huggingface.co/alisuleman525/snake-repairllama-7b-fim-run3).
4. A docker-based plausibility harness that successfully reproduces 71 of 161 BugsInPy bugs end-to-end, addressing the dataset-rot problem documented by [Aguilar et al. 2023](AguilarETAL23ReproducingBugsInPy.pdf).
5. Honest head-to-head benchmarks against three baselines (vanilla CodeLlama, Kimi v1-8K, Gemini 2.5 Flash) under identical protocol.

---

## Quick start

### 1. Clone with submodules

```bash
git clone --recurse-submodules https://github.com/AhsanAli-exe/SnakeLlama-PEFT-APR-Python-.git
cd SnakeLlama-PEFT-APR-Python-
```

If you forgot `--recurse-submodules`:
```bash
git submodule update --init --recursive
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Run inference with the trained adapter

The trained LoRA adapter loads on top of the publicly downloadable `codellama/CodeLlama-7b-hf` base model. Approximately 4.5 GB of GPU VRAM is sufficient under 4-bit quantization. Use the inference notebook:

```
notebooks/snakellama/01_snakellama_generations_(em,ast,compile).ipynb
```

### 4. Reproduce the commercial baselines

The Kimi and Gemini inference scripts are top-level entry points. Add your own API keys (currently placeholders in the source) and run:

```bash
python run_kimi.py    --only quixbugs
python run_kimi.py    --only bugsinpy
python run_gemini.py  --only quixbugs
python run_gemini.py  --only bugsinpy
```

Both scripts write generations in the same JSONL schema as the trained-adapter output, and are resume-safe (Ctrl-C and rerun).

### 5. Reproduce docker plausibility (BugsInPy)

Requires Docker. From the repo root:

```bash
# Build the bugsinpy-setup image (one-time, ~15 min)
docker build -t bugsinpy-setup BugsInPy/

# Run the 4-worker plausibility orchestrator for any model
python scripts/run_bugsinpy_4workers.py --model snakellama
```

See `scripts/PANDAS_FRIEND_README.md` for the heavier pandas-only run, which is set up to be executed on a separate workstation due to its ~6-hour wall time.

### 6. Re-score everything

The canonical four-model comparison notebook produces all the tables, the per-bug heatmaps, the exclusive-solves lists, and the EM ∪ Plausibility union scores from the JSONLs in `results/`:

```
notebooks/comparison/01_four_model_comparison.ipynb
```

---

## What's in this repo

```
.
├── BugsInPy/                 # forked + pinned BugsInPy submodule with our Dockerfile
├── data/                     # eval JSONLs (QuixBugs 40, BugsInPy 161 verified, 50-bug subset)
├── train/                    # training notebook, multi-GPU script, data prep
├── src/                      # inference, postprocess, metrics, patcher modules
├── notebooks/                # per-model evaluation + canonical 4-model comparison
│   ├── baseline/             #   vanilla CodeLlama scoring
│   ├── snakellama/           #   our trained adapter scoring
│   ├── Kimi/                 #   Kimi metrics
│   ├── Gemini/               #   Gemini metrics
│   └── comparison/           #   ← FOUR-MODEL COMPARISON (the main results notebook)
├── scripts/                  # docker plausibility orchestrators, pandas pipeline, audits
├── results/                  # per-model generations + plausibility outputs
│   ├── codellama-baseline/
│   ├── snakellama/
│   ├── kimi-moonshot/
│   ├── gemini-2.5-flash/
│   └── reproducible_bug_ids.txt   # ← the 71-bug docker anchor set
├── run_kimi.py               # 10-candidate Kimi inference, both datasets, resume-safe
├── run_gemini.py             # 10-candidate Gemini inference, thinkingBudget=0, resume-safe
├── realign_indents.py        # post-hoc indent fix for chat-model outputs
├── context.md                # FULL project narrative (~1300 lines, day-1 to docker plausibility)
└── README.md                 # this file
```

The deep technical narrative — every measurement decision, every dead end, every commit reference — lives in [`context.md`](context.md). The four-model comparison notebook is the canonical source for the headline tables.

---

## Methodology in 30 seconds

We train a tiny LoRA adapter on top of frozen `CodeLlama-7B-hf` using the original RepairLLaMA paper's exact hyperparameters: rank 8, alpha 16, applied to the `q_proj` and `v_proj` attention projections only (about 4.19 million trainable parameters, 0.062 % of the base model). Training runs for one epoch over 80,597 samples at effective batch size 64 with learning rate 5e-4 cosine decay, in 4 hours 19 minutes on a single A100 80GB GPU.

Inference uses the paper's protocol: 10 candidate patches per bug, sampling with temperature 1.0 and top-p 0.95, max 256 new tokens. Each generation is scored against four levels of correctness — exact match, AST match, compilable, and (where the project environment is reproducible under docker) plausible — at Top-1, Top-3, and Top-10.

The input format (IR4) presents the buggy function with the buggy lines kept as `# Buggy code:` comments and a `<FILL_ME>` infill placeholder at the bug site. The output format (OR2) is just the replacement lines. Both formats are direct Python adaptations of the original Java IR4 / OR2 representations from Silva et al.

---

## Citing this work

If you build on this repository, please cite:

```bibtex
@misc{snakerepairllama2026,
  title  = {Snake-RepairLLaMA: A Parameter-Efficient Fine-Tuned Model
            for Automated Program Repair in Python},
  author = {Ahsan Ali and Ali Suleman and Muneeb Ur Rehman},
  year   = {2026},
  note   = {Final Year Project, FAST-NUCES Karachi.
            Supervisor: Dr. Muhammad Rafi. Co-Supervisor: Dr. Atif Tahir.},
  url    = {https://github.com/AhsanAli-exe/SnakeLlama-PEFT-APR-Python-}
}
```

The trained adapter is also citable directly via its HuggingFace handle:
[`alisuleman525/snake-repairllama-7b-fim-run3`](https://huggingface.co/alisuleman525/snake-repairllama-7b-fim-run3).

---

## Acknowledgements and prior work

This project would not have been possible without three pieces of foundational work:

- **RepairLLaMA** by André Silva, Sen Fang, and Martin Monperrus (2024) — the original Java fine-tuning recipe we adapt to Python.
- **CodeLlama** by Meta AI (2023) — the foundational pre-trained code model.
- **Reproducing and Improving the BugsInPy Dataset** by Faustino Aguilar, Samuel Grayson, and Darko Marinov (UIUC, 2023) — the dataset-rot study that motivated and informed our docker plausibility pipeline.

The BugsInPy benchmark (Widyasari et al., 2020) and the QuixBugs benchmark (Lin et al., 2017) are the standard Python APR evaluation sets we use.

---

## Project team

| Name | Roll # | Role |
|---|---|---|
| Ahsan Ali | 22K-4036 | Co-lead — training, docker plausibility, four-model evaluation |
| Ali Suleman | 22K-4060 | Co-lead — dataset construction, baseline + adapter training, scoring metrics |
| Muneeb Ur Rehman | 22K-4025 | Co-lead — infrastructure, distributed pandas pipeline, audits |

**Supervisor**: Dr. Muhammad Rafi  •  **Co-Supervisor**: Dr. Atif Tahir
**Institution**: National University of Computer and Emerging Sciences, FAST School of Computing, Karachi Campus
**Term**: Spring 2026
