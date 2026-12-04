# 00_start: what is in a pw.x output, and what does each tag change?

Templates used by the *00_start* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb).
The notebook fills the `__NAME__` placeholders with `str.replace`, changing one tag at a time,
runs `pw.x` in `runs/00_start/<material>/<parameter>/` and reads the output with the regular expressions in `PWRX`.
Both crystals are at the experimental lattice constant.

| Placeholder | Tag | Default in the notebook |
|---|---|---|
| `__ECUTWFC__` | `ecutwfc` (Ry) | 30 |
| `__ECUTRHO__` | `ecutrho` (Ry) | 240 |
| `__K__` | Monkhorst–Pack mesh `K K K` | 6 |
| `__S__` | mesh shift `S S S` (0 or 1) | 0 |
| `__NOSYM__` | `nosym` | `.false.` |
| `__NOINV__` | `noinv` (time reversal k → −k) | `.false.` |
| `__DEGAUSS__` | `degauss` (Ry), `al.scf.template` only | 0.02 |
| `__PSEUDO_DIR__` | `pseudo_dir` | `PSEUDO_DIR` at the top of the notebook |

Experiments: baseline Si/Al run, `ecutwfc` scan (plane waves, FFT grid, time), `ecutrho` scan at fixed
`ecutwfc`, k-mesh with symmetry on / `nosym` / `nosym + noinv`, shifted vs unshifted mesh, and `degauss` for Al.
