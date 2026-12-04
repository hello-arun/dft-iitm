# 15_scf: production SCF, charge density and ELF

Inputs used by the *15_scf* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb). All runs for one material go to `runs/15_scf/<material>/` (they share `tmp/`).
Placeholders: `__CELLDM__` (relaxed, from 10_relax), `__ECUTWFC__`, `__ECUTRHO__`, `__K__` (from 05_convergence), `__PSEUDO_DIR__`.

| File | What it does |
|---|---|
| `si.scf.template`, `al.scf.template` | Self-consistent calculation → converged density |
| `si_atomic.scf.template`, `al_atomic.scf.template` | Same, with `electron_maxstep = 0`: saves the starting guess (superposition of atomic densities) |
| `*.rho.pp.in` | `pp.x`: write the valence density (`plot_num = 0`) as a `.cube` file |
| `*.elf.pp.in` | `pp.x`: write the electron localization function (`plot_num = 8`) as a `.cube` file |
