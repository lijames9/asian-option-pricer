# Pricing path-dependent options: Asian and barrier options

Monte Carlo and closed-form pricing of path-dependent options under Black–Scholes (geometric
Brownian motion), with convergence analysis, discretization schemes and Greeks.

Team project for ACT460 (Stochastic Methods for Finance), University of Toronto, Fall 2025,
by Aarya Jha, James Li, Ziana Suleman and Harvi Karatha.

- [`asian_option_pricing.ipynb`](asian_option_pricing.ipynb): all code, with outputs
- [`report.pdf`](report.pdf): the full write-up (18 pages), derivations in the appendix

## What's covered

| | Topic | Method |
|---|---|---|
| Q1 | Arithmetic Asian call | Monte Carlo under GBM; convergence in number of paths and time steps, 95% CIs |
| Q2 | Parameter sensitivity | Price vs risk-free rate, volatility, strike and maturity |
| Q3 | Discretization | Euler, Milstein and a second-order scheme; accuracy vs cost |
| Q4 | Greeks | Delta, Vega and Rho of the Asian call, compared with a European call |
| Q5 | Geometric Asian call | Closed-form price for discrete monitoring, validated against Monte Carlo |
| Q6 | Up-and-out put | Analytical and Monte Carlo pricing, effect of the barrier level |

## Key results

Parameters: S₀ = K = 100, r = 5%, σ = 40%, T = 1 year, 100,000 paths.

| Option | Price | 95% CI |
|---|---|---|
| Arithmetic Asian call, Monte Carlo (m = 252 steps) | 10.064 | ±0.102 |
| Geometric Asian call, closed form (m = 252) | **9.396** | |
| Geometric Asian call, Monte Carlo (m = 252) | 9.376 | ±0.095 |
| Up-and-out put (H = 120), closed form / Monte Carlo, as reported | 9.79 / 10.03 | |

The geometric closed form sits inside the Monte Carlo confidence interval. The arithmetic Asian is worth
more than the geometric one (arithmetic mean ≥ geometric mean), which is why the geometric
closed form is the standard control variate for pricing arithmetic Asians.

## Correction to the submitted version

The report as submitted gives the geometric Asian closed-form price as **9.63**, against a
simulated 9.33: a gap of 0.30, about six Monte Carlo standard errors. The cause was in the
closed-form code: the geometric average is lognormal with drift and variance over the *average
monitoring time* T̄ = (1/m)·Σ tᵢ ≈ 0.502, but the payoff is paid at maturity, so it must be
discounted over T = 1, not T̄. The original code reused `T` for T̄ and discounted over half a year.
The notebook here has the one-line fix (price 9.396, now consistent with simulation); the report
PDF is left as submitted.

## Running it

```bash
pip install numpy scipy pandas matplotlib
jupyter notebook asian_option_pricing.ipynb
```

The convergence runs go up to 100,000 time steps × 100,000 paths and take a long time; lower
`m` and `num_simulations` at the top of each cell for a quick run.
