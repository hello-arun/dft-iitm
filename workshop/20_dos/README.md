# 20_dos: density of states

Inputs used by the *20_dos* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb). All runs for one material go to `runs/20_dos/<material>/` (they share `tmp/`).

| File | What it does |
|---|---|
| `si.scf.template`, `al.scf.template` | SCF on the normal k-mesh → converged density |
| `si.nscf.template`, `al.nscf.template` | Non-self-consistent run on a dense mesh (`__K__`), `nbnd = 8`, `occupations = 'tetrahedra_opt'` |
| `si.dos.template`, `al.dos.template` | `dos.x` → `__FILDOS__` (E, DOS, integrated DOS; E_F in the header) |
| `si.projwfc.in`, `al.projwfc.in` | `projwfc.x` → DOS projected on atomic s and p orbitals (`<mat>.pdos_atm#..._wfc#...`) |
