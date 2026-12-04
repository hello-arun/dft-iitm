# 25_bands: band structure

Inputs used by the *25_bands* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb). All runs for one material go to `runs/25_bands/<material>/` (they share `tmp/`).

| File | What it does |
|---|---|
| `si.scf.template`, `al.scf.template` | SCF → converged density |
| `si.bands.template`, `al.bands.template` | `calculation = 'bands'` along L – Γ – X – W – K – Γ (`K_POINTS tpiba_b`, 2π/a units), `nbnd = 8` |
| `si.bands_pp.in`, `al.bands_pp.in` | `bands.x` → `<mat>.bands.dat.gnu` (path coordinate, E) and the x-position of each high-symmetry point in its output |
