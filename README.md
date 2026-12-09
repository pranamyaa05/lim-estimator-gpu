# lim-estimator-gpu

Brute-force estimation of the **local integrity measure (LIM)** — the radius of the largest ball around an attractor
that lies inside its basin — on CPUs and GPUs, with certified reference values and a benchmark against DynIn.
Application: steady convection rolls of a generalized Lorenz model of ferroconvection.

Authors: Deeksha R, Pranamya R, Dummu Nishitha, Nila Prabakumar
(mentors: Dr. G. Jayalatha, Prof. Shraddha H. D.), RV College of Engineering, Bengaluru.

## Contents

| Folder | What it holds |
|---|---|
| `ferro/` | the estimator (`gpu_lim.py`: Numba CPU and Numba-CUDA GPU) and the model (`model.py`) |
| `scripts/` | every computation: references, certificates, audits, benchmarks; `paper_figures.py` makes the figures |
| `data/` | certified references, certificates, audits, timing and DynIn results (CSV / NPY) |
| `figures/` | figures (`figures/paper/` is written by `scripts/paper_figures.py`) |
| `matlab/` | DynIn baseline and our implementation of the Szabó–Habib continuation |
| `colab/` | GPU notebook (Google Colab, T4) |
| `tests/` | unit tests (`pytest`) |
| `docs/` | lab notes of the model validation, DynIn baseline and GPU estimator phases |

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/paper_recompute_claims.py   # recompute the M1 = 20 benchmark numbers from data/
python scripts/paper_figures.py            # regenerate the figures in figures/paper
python -m pytest tests
```

The GPU path needs an NVIDIA GPU with CUDA; everything else runs on CPU.

### Tiny CPU example

Estimate the LIM for the default ferroconvection parameters (`r = 8.0`, `M1 = 20.0`) along 64 Fibonacci-sphere directions (runs on CPU in ~3 seconds):

```python
from ferro.gpu_lim import estimate
from ferro.lim_reference import fibonacci_sphere
from ferro.model import Params

res = estimate([Params(r=8.0)], fibonacci_sphere(64), backend="cpu")
print(f"LIM = {res['LIM'][0]:.6f}")  # LIM = 3.348127
```

## Main results

- Certified LIM at 30 parameter points in four cases (M1 = 0 Lorenz, 5, 20, 50).
- Estimator worst error 1.6·10⁻³ % on every CPU and GPU tested; DynIn + continuation 0.8 % mean, 1.7 % worst.
- About a quarter to a third of DynIn's values fail a re-integration check of their critical point.
- 111-value sweep: GPU 9.1 s vs DynIn + continuation 751 s on the same laptop.
- LIM ~ 3.83 √(r_H − r) near the subcritical Hopf point; the basin boundary is the stable manifold of the Hopf orbit.

## License

MIT (see `LICENSE`). DynIn is © its authors and is not redistributed here (MATLAB File Exchange 180226).
