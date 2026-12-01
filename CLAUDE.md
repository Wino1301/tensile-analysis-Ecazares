# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Course material for MASE6401 (Fall 2026): Jupyter notebooks that teach pandas by analyzing MTS tensile-test exports of metals. The audience is students, so notebook code is deliberately verbose and heavily commented. Keep that teaching style when editing notebooks; `tensile.py` is the one place written as a reusable module.

## Running

There is no build, lint, or test suite. "Running" means executing notebooks, which must be done from `notebooks/` (all paths are relative to it, and `tensile.py` is imported from the same folder).

```bash
cd notebooks
jupyter lab                                   # interactive
jupyter nbconvert --to notebook --execute MASE6401_Compare_Tests.ipynb --output-dir <scratch dir>   # headless smoke test
```

- Execute into a scratch `--output-dir`, not `--inplace`, unless asked to update the committed outputs.
- Executing writes `results/*.png` and `notebooks/__pycache__/`; neither is gitignored, so clean up artifacts you did not mean to add.
- Required packages: pandas, numpy, matplotlib, openpyxl (for `.xlsx`). The local conda env `pinn311` has them. `environment.yml` is an unrelated PyTorch/CUDA export of that env with Windows-only pins; it does **not** list pandas/matplotlib/openpyxl and cannot recreate a working env on its own.

## Data format (MTS exports, `data/MTS_metals/`)

File names encode `<test#>_<material>_<run>.xlsx` (e.g. `4_1018_run249.xlsx`); `tensile.test_label` parses this. Each workbook:
- **Sheet1**: one row of specimen metadata and MTS results; geometry columns used are `Area (mm²)`, `Width (mm)`, `Thickness (mm)`, `Initial Marked Gage Length (mm)` (note the non-ASCII `²`). It also holds the machine-computed `Modulus of Elasticity`, `Yield Strength (Offset = 0.2%)` and `Ultimate Tensile Strength` (all `N/mm²` = MPa), which serve as reference values for checking computed properties.
- **Sheet2**: time series, read with `header=1` (row 0 is blank): `Index`, `Load (N)`, `Crosshead (mm)`, `Extensometer (mm)`, `Time (sec)`.
- Sheet3 also exists; lesson 1 uses it only as an exercise.

`4_Al_Data_Corrupted.xlsx` is intentionally broken (bad leading rows, wrong dtypes, NaNs) for the cleaning walkthrough in Adv_Pandas section 7. Exclude it from any "all tests" processing, as `MASE6401_Compare_Tests.ipynb` does.

## Notebook progression and the shared pipeline

1. `MASE6401_Pandas.ipynb` (sections 1–4): `os` paths, loading, Series vs DataFrame, selection, filtering, missing data.
2. `MASE6401_Adv_Pandas.ipynb` (sections 5–7): stress/strain, preload removal, UTS, elongation, summary table, plotting, corrupted-file cleaning. Each step is done inline for teaching.
3. `MASE6401_Compare_Tests.ipynb`: the same pipeline via `tensile.py` (`list_test_files` -> `load_test` -> `stress_strain`), overlaid across all clean tests.

The pipeline is engineering stress = load / area, strain = extensometer / gauge length, after dropping rows with load ≤ 10 N (`DEFAULT_LOAD_THRESHOLD_N`). If you change this math, keep `tensile.py` and the inline Adv_Pandas version consistent.

## Known quirks

- Lessons 1–2 compute `project_root` as the parent of `os.getcwd()`, so they also assume the kernel starts in `notebooks/`. They also define `data/MTS_SG`, which does not exist in the repo.
- Adv_Pandas loads `os.listdir(mts_metals_dir)[0]` unsorted, so the "example file" can differ by OS (and can pick up `.DS_Store` or `~$` lock files). `tensile.list_test_files` exists to avoid exactly this.
- "Practice Exercise" / `# Your code here` cells are student exercises; leave them empty. Adv_Pandas 5.6 (Young's modulus) and 5.7 (0.2% offset yield) have headings but no code yet; ask before filling them in.
- `README.md` is still a placeholder.
