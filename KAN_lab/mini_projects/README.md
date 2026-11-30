# KAN mini-projects — takeaway homework (UPC FIB, December 2026)

Andreas Pester (BUE) · Maha Muttardi (AUC)

Seven self-study projects that extend the [KAN lab](../KAN_Lab_UPC_FIB.ipynb). Each notebook runs on a free Colab CPU runtime, has **TODO** cells to complete and **checkpoint** values from a reference run so you can check yourself. There is no grading; reference solutions are on the separate `solutions` branch — try first.

| # | Track | Project | Effort | Open |
|---|---|---|---|---|
| 1 | Scientific ML | PIKAN-lite: recover a diffusion coefficient from sparse noisy sensors | 8–10 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP1_PIKAN_lite_diffusion.ipynb) |
| 2 | Scientific ML | KAN-ODE on Lotka–Volterra with a missing interaction term | 8–10 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP2_KAN_ODE_Lotka_Volterra.ipynb) |
| 3 | Scientific ML | Basis ablation for a PINN: B-spline vs Chebyshev vs RBF | 6–8 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP3_PINN_basis_ablation.ipynb) |
| 4 | Scientific ML | Spectral-bias test on sin(ωx) | 6 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP4_spectral_bias.ipynb) |
| 5 | Time series | Rolling-origin backtest: KAN vs MLP vs DLinear vs seasonal-naive | 8 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP5_rolling_origin_backtest.ipynb) |
| 6 | Time series | Probabilistic KAN: calibration and interval coverage | 8–10 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP6_probabilistic_KAN.ipynb) |
| 7 | Time series | Interpretable forecasting: which lags survive pruning? | 6–8 h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/mini_projects/MP7_lags_survive_pruning.ipynb) |

**Rules for every project:** same budget for every model (stated) · five or more seeds, mean ± sd · no leakage · at least one simple baseline · one honest limitation.

Software: pykan 0.2.8 (pinned in each notebook), PyTorch, NumPy, SciPy, scikit-learn, pandas — all available on Colab.
