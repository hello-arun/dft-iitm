# 10_relax: equilibrium lattice constants of Si and Al

Variable-cell relaxation (`calculation = 'vc-relax'`) used by the *10_relax* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb).
Both inputs start from a lattice constant that is deliberately too large (Si 5.60 Å, Al 4.20 Å), and `pw.x` has to find the PBE equilibrium value.
The cutoff and k-mesh (`__ECUTWFC__`, `__ECUTRHO__`, `__K__`) are the converged values from 05_convergence.

Key settings: `ibrav = 0` with explicit `CELL_PARAMETERS alat`, BFGS for ions and cell, `cell_dofree = 'all'` (symmetry keeps the fcc shape, so only `a` changes),
`press_conv_thr = 0.5` kbar.
