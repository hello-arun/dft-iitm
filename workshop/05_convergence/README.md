# 05_convergence: plane-wave cutoff and k-point mesh

Templates used by the *05_convergence* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb).
Placeholders: `__ECUTWFC__`, `__ECUTRHO__`, `__K__`, `__PSEUDO_DIR__`. One input per value is written to
`runs/05_convergence/<material>/{ecutwfc,kmesh}/` and total energy and pressure are plotted against the parameter.

| File | System | Occupations |
|---|---|---|
| `si.scf.template` | Si, diamond, experimental a = 5.431 Å | `'fixed'` (insulator) |
| `al.scf.template` | Al, fcc, experimental a = 4.05 Å | `'smearing'`, `mv`, 0.02 Ry (metal) |

Both pseudopotentials are ultrasoft/PAW, so `ecutrho = 8 × ecutwfc` throughout.
