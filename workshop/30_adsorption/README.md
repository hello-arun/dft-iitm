# 30_adsorption: NH3 on graphene

Templates used by the *30_adsorption* section of [`notebooks/notebook_final.ipynb`](../../notebooks/notebook_final.ipynb).
The notebook builds the geometry (4 × 4 graphene, 32 C atoms, plus one NH3 molecule above a hexagon centre, N down,
as reported most stable by Leenaerts, Partoens and Peeters, Phys. Rev. B **77**, 125416 (2008)) at several heights
for a binding curve. NH3 is closed-shell, so all runs are non-magnetic (no spin polarization, no spin-orbit coupling). It fills:

| File | What it does |
|---|---|
| `adsorption.scf.template` | SCF for graphene, the isolated molecule (same cell) or graphene + molecule. Placeholders for the atoms, cell and `vdw_corr` |
| `adsorption.rho.pp.template` | `pp.x`: total valence density as `<prefix>.rho.cube`, used for Δρ = ρ(graphene+mol) − ρ(graphene) − ρ(mol) |

Runs go to `runs/30_adsorption/<functional>/` (`pbe` and `pbe_d3`).
