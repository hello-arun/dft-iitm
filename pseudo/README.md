# Pseudopotentials

This folder holds the pseudopotentials (PPs) used in the workshop.

| File | Element | Type | ecutwfc / ecutrho (Ry) | Library |
|---|---|---|---|---|
| `Si.pbe-n-rrkjus_psl.1.0.0.UPF` | Si | ultrasoft | 30 / 240 | SSSP 1.3.0 PBE precision (from PSlibrary 1.0.0) |
| `Al.pbe-n-kjpaw_psl.1.0.0.UPF` | Al | PAW | 30 / 240 | SSSP 1.3.0 PBE precision (from PSlibrary 1.0.0) |
| `C.pbe-n-rrkjus_psl.1.0.0.UPF` | C | ultrasoft | ≥ 40 (file's suggestion) | PSlibrary 1.0.0 |
| `H.pbe-rrkjus_psl.1.0.0.UPF` | H | ultrasoft | ≥ 46 (file's suggestion) | PSlibrary 1.0.0 |
| `N.pbe-n-rrkjus_psl.1.0.0.UPF` | N | ultrasoft | ≥ 44 (file's suggestion) | PSlibrary 1.0.0 |
| `O.pbe-n-rrkjus_psl.1.0.0.UPF` | O | ultrasoft | ≥ 47 (file's suggestion) | PSlibrary 1.0.0 |

The cutoffs are the values SSSP recommends. When a calculation uses several elements, take the **largest** recommended cutoffs among them.

## Why pseudopotentials?

Core electrons are tightly bound and barely take part in bonding, but their wavefunctions (and the wavefunctions of valence electrons near the nucleus) oscillate rapidly. Describing them with plane waves would need an enormous cutoff. A pseudopotential replaces the nucleus plus core electrons with a smooth effective potential. Only the valence electrons are treated explicitly, and their wavefunctions are smooth inside a core radius $r_c$.

## Types of pseudopotentials

| Type | Idea | Cutoff | Notes |
|---|---|---|---|
| **Norm-conserving (NC)** | The pseudo-wavefunction holds the same charge inside $r_c$ as the true one | High | Simplest and most robust. `ecutrho = 4 × ecutwfc`. Required by some features in QE (e.g. meta-GGA, Raman). Examples: ONCV (SG15, PseudoDojo), Troullier–Martins |
| **Ultrasoft (US)** | Drops the norm-conservation constraint, so the wavefunctions can be much smoother. The missing charge is added back as localized *augmentation charges* | Low (wavefunctions) | Needs `ecutrho ≈ 8–12 × ecutwfc`. Vanderbilt, RRKJ-US (PSlibrary), GBRV |
| **PAW** (projector augmented wave) | Like US, but keeps a transformation back to the all-electron wavefunctions, so all-electron quantities can be reconstructed | Low (wavefunctions) | Accuracy close to all-electron methods. Needs `ecutrho ≈ 8–12 × ecutwfc`. PSlibrary (`kjpaw`), JTH/PseudoDojo |

Other things to check when choosing a PP:
- **Functional:** use a PP generated with the same functional as your calculation (PBE PP for PBE runs).
- **Semicore states:** for some elements (e.g. transition metals, alkalis) the outer core (semicore) s/p/d shells should be included in the valence for accuracy. This costs more electrons and a higher cutoff.
- **Nonlinear core correction (NLCC):** improves the exchange-correlation description where core and valence densities overlap, important for magnetism.
- **Relativistic treatment:** scalar-relativistic is the default. A fully relativistic PP is needed for spin–orbit coupling.

## Where to get pseudopotentials

| Source | What it is | Link |
|---|---|---|
| **SSSP** (Standard Solid-State Pseudopotentials) | Curated, tested library (best PP per element from several sources), in *efficiency* and *precision* versions, with recommended cutoffs | https://www.materialscloud.org/discover/sssp |
| **PSlibrary** | Large set of US and PAW PPs for QE (by A. Dal Corso) | https://dalcorso.github.io/pslibrary/ |
| **PseudoDojo** | Tested NC (ONCVPSP) and PAW (JTH) tables, with cutoff hints | http://www.pseudo-dojo.org |
| **SG15** | Optimized NC (ONCV) PPs | http://www.quantum-simulation.org/potentials/sg15_oncv/ |
| **GBRV** | US PPs designed for high-throughput calculations | https://www.physics.rutgers.edu/gbrv/ |
| **QE PP page** | Overview, legacy tables and links to other libraries | https://pseudopotentials.quantum-espresso.org/home |

Always cite the original source of a PP. The SSSP page lists the source of each element.

## Naming convention in Quantum ESPRESSO

QE PP files are named `Element.description.UPF`, where the description is

```
[field1-][field2-]field3-[field4-]field5[_field6]      ([...] = optional)
```

| Field | Meaning | Values |
|---|---|---|
| 1 (optional) | Relativistic treatment | `rel` = fully relativistic (for spin–orbit). If absent: scalar-relativistic |
| 2 (optional) | Core hole | `starNl` = one core hole in state Nl, `starhNl` = half core hole |
| 3 | Exchange-correlation functional | `pz` (LDA), `vwn`, `pbe`, `pbesol`, `blyp`, `pw91`, `tpss`, … |
| 4 (optional) | Semicore / core correction | `s`, `p`, `d` = semicore s/p/d states in valence. `n` = nonlinear core correction. `f` = f states kept in the core |
| 5 | Pseudization method / PP type | `rrkj` (NC), `mt` (NC, Martins–Troullier), `bhs` (NC), `van` / `rrkjus` (ultrasoft), `kjpaw` / `bpaw` (PAW), `ae` (all-electron) |
| 6 (optional) | Free field: version or author | e.g. `psl.1.0.0` = PSlibrary version 1.0.0 |

**Examples**
- `Si.pbe-n-rrkjus_psl.1.0.0.UPF` → Si, PBE, nonlinear core correction, RRKJ **ultrasoft**, PSlibrary 1.0.0
- `Al.pbe-n-kjpaw_psl.1.0.0.UPF` → Al, PBE, nonlinear core correction, **PAW** (Kresse–Joubert), PSlibrary 1.0.0
- `Zn.pbe-dnl-rrkjus_psl.1.0.0.UPF` → Zn, PBE, 3d semicore in valence + NLCC, ultrasoft, PSlibrary 1.0.0

Not every library follows this convention. PseudoDojo files are named like `Si_std.upf`, SG15 like `Si_ONCV_PBE-1.2.upf`, and GBRV like `si_pbe_v1.uspp.F.UPF`. Always check the file header (`<PP_HEADER>`: `pseudo_type`, `functional`, `z_valence`, `core_correction`, `relativistic`):

```bash
grep -A25 "<PP_HEADER" Si.pbe-n-rrkjus_psl.1.0.0.UPF
```

## Using them in a QE input

```
&CONTROL
  pseudo_dir = '../pseudo'       ! folder containing the .UPF files
/
...
ATOMIC_SPECIES
  Si  28.086  Si.pbe-n-rrkjus_psl.1.0.0.UPF
```
