# RL for RAG: Reward Design for Grounded Answering and Abstention

MSML635 · Group 5 — Dakshi Goel, Chaitanya Bagul, Aadit Man

We fine-tune **Qwen3-0.6B (LoRA)** with RL so a RAG system answers only when the retrieved
evidence supports it, quotes evidence that really is in the passages, and abstains otherwise.
Baseline reward **R0** is GRACE-style ([arXiv:2601.04525](https://arxiv.org/abs/2601.04525)).
We add two reward designs and a second optimizer:

| | What | Idea |
|---|---|---|
| **R1** | cost-sensitive reward | hallucinating on an unanswerable question costs `-λ`; ungrounded quotes lose format credit |
| **R2** | hard-gated, multiplicative reward | format, path and quality are gates; any failed gate gives reward 0 |
| **DAPO** | optimizer (vs GRPO) | Clip-Higher, dynamic sampling, token-level loss, no KL term |

📊 **Final presentation (story + outputs): [`docs/Final_PRESENTATION_RL_RAG.pptx`](docs/Final_PRESENTATION_RL_RAG.pptx)**
· Interim report: [`docs/RL_Interim_Project_Report_Group_5.pdf`](docs/RL_Interim_Project_Report_Group_5.pdf)

![Architecture](docs/architecture/rl-rag-colab-architecture-horizontal.png)

## Results (HotpotQA validation, dense top-5 retrieval)

| Model | Balanced acc. | Answerable EM | Abstention | Format valid |
|---|---|---|---|---|
| Qwen3-0.6B, no RL | 42.78 | 9.12 | 76.44 | 79.96 |
| R0 + GRPO (baseline) | 54.01 | 18.25 | 89.78 | 99.20 |
| R1 + GRPO | 58.85 | 20.80 | 96.89 | 100.00 |
| R2 + GRPO | 58.74 | 19.71 | 97.78 | 99.20 |
| R1 + DAPO | 57.89 | 19.34 | 96.44 | 99.80 |
| R0 + DAPO | not run | | | |
| **R2 + DAPO** | **58.89** | 20.44 | 97.33 | 99.60 |

Source: [`results/results_table.csv`](results/results_table.csv). Single seed: R2+DAPO leads R1+GRPO by only
0.04–0.1 pt, which is within noise. All reward variants clearly beat R0.

## Repository layout

```
src/            library code (one tree for GRPO and DAPO)
  rewards/        r0_grace, r1_cost_sensitive, r2_hard_gated, overlong (DAPO, off by default), audit
  training/       dapo.py (DAPO trainer), colab_support, colab_plots, run_naming
  data/ eval/ prompts/ common/   loaders + retrievers, evaluation + judge, prompt, parsing
scripts/        train_colab.py (--optimizer grpo|dapo), evaluate_colab.py, analyze_colab.py,
                compare_optimizers.py, prepare_colab.py, package_colab.py, ...
configs/        r{0,1,2}_{grpo,dapo}.yaml (server/verl), r0_dapo_colab.yaml (settings used on Colab)
tests/          unit tests (GRPO + DAPO)
notebooks/
  grpo/           GRPO training + 3-reward evaluation on Colab
  dapo/           DAPO training + evaluation/comparison on Colab
results/        results_table.csv; grpo_run_20261121/ (earlier GRPO run artefacts, light files only)
docs/           presentation, interim report, architecture diagrams, COLAB_RUNBOOK.md (detailed guide)
```

### Notebooks

| Notebook | Purpose |
|---|---|
| `notebooks/grpo/RL_RAG_Colab_20_Steps.ipynb` | clean template: GRPO train + evaluate one reward |
| `notebooks/grpo/RL_RAG_Colab.ipynb` | clean template, original-style settings |
| `notebooks/grpo/RL_RAG_Final_GRPO_Rewards_DAPO_full_run.ipynb` | executed run: GRPO with R0/R1/R2, evaluation of all three, DAPO checkpoint evaluation, GRPO vs DAPO analysis (outputs kept) |
| `notebooks/dapo/RL_RAG_Colab_R0_DAPO.ipynb` | DAPO training (set `REWARD` to r0/r1/r2) |
| `notebooks/dapo/RL_RAG_R2_DAPO_Eval_and_Comparison.ipynb` | evaluate `r2_dapo` and compare all 6 runs |

## Quickstart

```bash
cd <repo root>
pip install -e ".[dev]"
pytest -m "not slow"                      # unit tests
python scripts/package_colab.py --out rl-rag-colab.zip   # upload this zip to a Colab GPU notebook
```

Then open a notebook from `notebooks/` in Colab (T4 or better), upload the zip when asked, and run
top to bottom. Train with `scripts/train_colab.py --optimizer grpo|dapo --reward r0|r1|r2`.
Full instructions: [`docs/COLAB_RUNBOOK.md`](docs/COLAB_RUNBOOK.md). Set `GROQ_API_KEY` in the environment only if you use the LLM judge.

## Notes

- Colab path uses TRL/Transformers, not verl/vLLM, so it is not an exact GRACE reproduction; DAPO here is our TRL implementation (`src/training/dapo.py`).
- `results/grpo_run_20261121/` is an earlier 75-step GRPO run (metrics, plots, adapters). Its numbers differ from the final table above, which comes from the presentation runs.
- Model checkpoints, optimizer states and the train/val jsonl splits are not tracked (see `.gitignore`); `scripts/prepare_colab.py` rebuilds the splits.

## References

GRACE (Zhao et al., 2026) · DAPO (Yu et al., 2025, arXiv:2503.14476) · GRPO / DeepSeekMath (Shao et al., 2024) · RAG (Lewis et al., 2020).
