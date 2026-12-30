# Reproducing and Extending iA* for Grid-Based Path Planning

A capstone project that re-evaluates **iA\*** (Imperative Learning-based A\* Search) on 64×64 Motion Planning (MP) maps and tests how it behaves when more obstacles are added.

> **Important:** the authors’ released checkpoint could not be loaded, so the iA\* results below come from a **self-trained model that barely trained**. They are not a reproduction of the authors’ model. See [Limitations](#limitations).

**Paper:** Chen, Yang and Wang, *iA\*: Imperative Learning-based A\* Search for Path Planning*, IEEE RA-L, 2025 ([arXiv:2403.15870](https://arxiv.org/abs/2403.15870))
**Official code:** [sair-lab/iAstar](https://github.com/sair-lab/iAstar) (pinned to commit `3e991fd`)

## Research question

On 64×64 MP maps, how does adding obstacles to free cells affect iA\*’s search-area reduction (Exp), runtime reduction (Rt), path length (PL) and success rate?

## Planners compared

| Planner | Description |
|---|---|
| A\* | Classical A\*, heuristic weight 1 (baseline) |
| WA\* | Weighted A\*, weight 2, no learning |
| iA\* | UNet-predicted cost map with A\* search, weight 2 |

WA\* shows how much of iA\*’s gain comes from the heuristic weight alone.

## Method

- **Data:** `all_064_moore_c16.npz` (3,200 train / 400 validation / 400 test maps). Seed 1234.
- **Model:** the notebook tries the released checkpoint, then CRC-verified recovery of the file, then self-supervised training. The downloaded checkpoint was truncated (only 33 of 118 weight tensors intact), so training was used.
- **Obstacle extension:** 0%, 5%, 10% and 20% of free cells blocked. Levels are nested, start and goal are preserved, and only maps solvable at every level are kept (385 of 400).
- **Metrics:** Exp and Rt are reductions relative to A\* on the same map, averaged per map. PL follows the paper’s Eq. 7. Success means a valid path through free cells.

## Results

Hardware: Google Colab, NVIDIA Tesla T4.

### Part 1: original maps (400 test maps)

| Planner | Searched cells | Time (s) | PL | Exp (%) | Rt (%) | Success (%) |
|---|---|---|---|---|---|---|
| A\* | 765.7 | 0.834 | 65.95 | 0.0 | 0.0 | 100 |
| WA\* | 201.8 | 0.223 | 68.38 | 74.9 | 74.7 | 100 |
| iA\* | 162.5 | 0.184 | 70.87 | 78.8 | 77.6 | 100 |

The paper (arXiv v4) reports Exp 69.4% and Rt 52.8% for iA\*. The higher values here do **not** mean this model is better: most of the reduction also appears with WA\*, and the setup differs from the paper’s.

### Per-environment average (8 environments, 100 maps each)

| Planner | Exp (%) | Rt (%) | PL | Success (%) |
|---|---|---|---|---|
| A\* | 0.00 | 0.00 | 73.05 | 100 |
| WA\* | 65.70 | 64.96 | 73.96 | 100 |
| iA\* | 69.56 | 67.87 | 75.32 | 100 |

### Part 2: obstacle density (385 maps)

| Metric | Planner | +0% | +20% |
|---|---|---|---|
| Exp (%) | WA\* | 75.2 | 73.1 |
| Exp (%) | iA\* | 79.1 | 77.8 |
| Rt (%) | WA\* | 75.0 | 73.2 |
| Rt (%) | iA\* | 77.8 | 76.7 |
| PL | A\* | 65.46 | 69.43 |
| PL | WA\* | 67.82 | 72.97 |
| PL | iA\* | 70.22 | 76.36 |

- **Exp** fell slightly for iA\* at +20% (paired change −1.32 points, 95% CI −2.39 to −0.19). No clear change at +5% or +10%.
- **Rt** showed no clear change at any level.
- **PL** increased at every level (+6.15 for iA\* at +20%). A\* paths also grew, but iA\*’s gap over A\* widened from about 4.8 to 6.9.
- **Success** stayed at 100%, which is expected because unsolvable maps were removed.

## Limitations

- **The model is effectively untrained.** Training ran for 2,836 steps (60 minutes), but validation loss stayed flat. The saved best checkpoint, used for all results, is from **step 20**.
- The authors’ pretrained model was not evaluated.
- Start/goal pairs are sampled by the official loader and may differ from the authors’.
- Runtime depends on hardware and on the Python/PyTorch A\* implementation.
- The official code changed after the paper was published.

## How to run

1. Open `iAstar_Capstone.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Select **Runtime → Run all**.

For a quick trial, set `N_MAPS = 20`, `TRAIN_MINUTES = 1` and `PER_ENVIRONMENT = False`. Results are saved to `results/` and downloaded as `iastar_results.zip`.

## Repository contents

| File | Description |
|---|---|
| `iAstar_Capstone.ipynb` | Main experiment; source of all numbers above |
| `iAstar_Final_Experiments.ipynb` | Earlier exploratory work with different settings; its numbers are not comparable |
| `PROPOSAL.md` | Original project proposal |

## Future work

- Evaluate an intact copy of the authors’ checkpoint.
- Investigate why validation loss does not decrease, then retrain.

## Python skills

HackerRank certificates:

- Python (Basic)
- Problem Solving (Basic)

Tools used in this project: Python, PyTorch, NumPy, pandas, Matplotlib and Google Colab.
