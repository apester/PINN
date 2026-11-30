# KAN lab — Theory and Applications (UPC FIB, December 2026)

Andreas Pester (BUE) · Maha Muttardi (AUC)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/apester/PINN/blob/main/KAN_lab/KAN_Lab_UPC_FIB.ipynb)

One notebook, three parts (pykan 0.2.8, CPU runtime is enough):

- **Part A** (everyone): fit, refine the grid, prune and recover exp(sin πx + y²).
- **Part B** (scientific ML): KAN-PINN vs MLP-PINN on y′ = −y + e⁻ˣ, and recovering λ in y′ = −λy from 10 noisy samples.
- **Part C** (time series): 168 h → 24 h forecasting; KAN vs MLP vs linear vs seasonal-naive under a chronological split.

Reference values from a CPU run are printed under each step.
