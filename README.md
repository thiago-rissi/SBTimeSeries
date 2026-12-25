# SBTimeSeries

## Setup (Python 3.10)

Mac / Linux:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows:

```bash
py -3.10 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Use the sampler in a new notebook (same folder)

```python
%run SBTS.ipynb

model = SBTS(data, h=0.2, dt=7/252)   # data: (M, N), without the starting 0
new = model.sample(1000, seed=0)
```

The first call takes a few seconds, while Numba compiles.

What is done so far:

    (i) SBTS (algorithm in the paper) is fully implemented and more efficient than the paper, runtime for 100 paths is 10x faster.
    (ii) Bandwidth selection method like in Aloudi et. al (2025), but also with option to average over all dates.
    (iii) fBM experiment and figures recreated + studied further in terms of series' length

General recommendations for the following:

    1. Any data generation you do, compute the distance (using nearest_distance) and ESS (diagnostics=True) for the SBTS. This will tell you if the SBTS is actually generating new data according to the true model or just copying the samples. For the distance, always compute it for two series coming from the true model first, so you have an idea of where the range of distance should fall, and then compute SBTS-sample distance.

    2. Try to reduce the discretization error by checking noise_floor and finding the a good $N^\pi$ that keeps the ratio $\sqrt{(t_{i+1}-t_i)/N^\pi}$ < $5%$. This bound is a choice

    3. Use all_dates=True when calling select_bandwidth() to get a stable (h,k) selection

## References

- Authors' code: https://github.com/hamdouchm/SBTimeSeries
- Choice of h and k: Alouadi et al. (2025), arXiv:2503.02943; De Marco et al. (2026), arXiv:2602.20011

