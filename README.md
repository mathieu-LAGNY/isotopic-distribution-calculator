# Isotopic Mass Spectrum Calculator

Desktop GUI for direct and inverse isotopic mass spectrum calculations.

## What it does

- **Direct calculation** — enter a molecular formula (e.g. `H2O`, `C6H12O6`) and get the full isotopic mass spectrum: every possible isotopologue with its mass and relative intensity.
- **Inverse calculation** — enter a molecular formula and a measured spectrum, and the tool solves for the oxygen isotope enrichment pattern (how many atoms at each distinct oxygen site are enriched).

## Origin

Made for the ¹⁷O / ¹⁸O isotopic distribution work of **Danielle Laurencin** and **Dorothée Berthomieu**. Calculation formulas designed by **Alain Berthomieu**.

## Quick start

```bash
uv sync --group dev
uv run python run_app.py
```

Or: `uv run python Interface/interface.py` (with `Interface/` on `PYTHONPATH`, as pytest does).

Data files `abondances/` and `spectrum_list.txt` live at the repository root.

## Features

- **Periodic table editor** — edit natural isotopic abundances for every element (C, H, O, Fe, …).
- **Molecular formula parser** — standard chemical notation, including two-letter elements (Cl, Br, etc.).
- **Resolution & sensitivity controls** — merge peaks within a resolution threshold; filter low-intensity peaks.
- **Export** — results to Excel (`.xlsx`) or PNG chart.
- **Interactive spectrum chart** — matplotlib bar chart shown in a popup.
- **Keyboard shortcuts** — F5 / Ctrl+Enter to run, Enter to compute from active field, Escape to close dialogs.
- **Accessibility** — high-contrast hints, screen-reader-friendly tables (see [docs/accessibility.md](docs/accessibility.md)).

## Frozen desktop app

```bash
uv sync --group build
cd Interface
uv run python build_exe.py
```

| OS | Output |
|----|--------|
| Windows | `Interface/dist/interface.exe` (about 40–120 MiB) |
| Linux / macOS | `Interface/dist/interface` |

The bundle unpacks to a temp folder on first start and copies `abondances/` and `spectrum_list.txt` next to the binary. Startup is slower than running from source.

Smoke check:

```powershell
$env:MASS_SPEC_SMOKE = "1"
$env:MASS_SPEC_SMOKE_OUT = "smoke.txt"
Start-Process -FilePath ".\interface.exe" -Wait
Get-Content smoke.txt
```

## Tests

```bash
uv run pytest
```

## Maintenance

- **Dependencies:** run `uv lock --upgrade` (or upgrade named packages), then `uv sync --group dev` and `uv run pytest`.
- **GitHub Actions:** Dependabot opens monthly PRs for Actions and Python deps. Merge when CI is green.
- **Releases:** bump `version` in `pyproject.toml`, commit, tag `v<version>`, and push the tag to build new binaries.

## Layout

| Path | Role |
|------|------|
| `Interface/` | Application code (`interface.py`, `Main.py`, `calcul_*.py`, UI helpers) |
| `abondances/` | Natural isotopic abundances (`abondances.txt`) |
| `spectrum_list.txt` | Default measured spectrum for inverse mode |
| `tests/` | pytest suite |
| `scripts/` | Release packaging helpers (CI) |
| `docs/` | Accessibility and packaging notes |
| `TODO.txt` | Follow-ups |

Calculation cores `calcul_direct.py` and `calcul_inverse.py` keep legacy French comments by project convention.

## Environment variables

| Variable | Purpose |
|----------|---------|
| `MASS_SPEC_LOG=DEBUG` | Enable detailed console logs |
| `MASS_SPEC_A11Y_HIGH_CONTRAST=1` | Higher-contrast hints for accessibility |

## Contact

m.lagny@laposte.net
