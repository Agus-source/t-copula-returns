# Copulas: Extraction and Combination

A hands-on walkthrough of modeling the joint distribution of financial returns by separating **marginal behavior** from the **dependence structure** via copula theory, applied to AAPL and JPM daily returns.

## Motivation

Sklar's theorem tells us that any joint distribution can be decomposed as

$$H(x_1, x_2) = C\bigl(F_1(x_1),\, F_2(x_2)\bigr)$$

where $F_1, F_2$ are the marginal CDFs and $C$ is the **copula** — a function on $[0,1]^2$ that carries *only* the dependence information. This means we can:

1. Fit each asset's marginal distribution separately (allowing heavy tails, skew, etc.).
2. Model the dependence structure independently via a copula.
3. Recombine them to simulate scenarios that match both the individual return behavior and the joint co-movements — something a multivariate Normal cannot do when returns have fat tails.

## Pipeline

| Step | What happens |
|------|--------------|
| 1 | Pull daily adjusted closes from Yahoo Finance and compute returns |
| 2 | Fit Student-t marginals to each series |
| 3 | Build pseudo-observations via rank transform → empirical copula |
| 4 | Fit a bivariate t-copula (ρ via normal scores, ν via MLE) |
| 5 | Simulate from the fitted copula using the $W / \sqrt{S/\nu}$ construction |
| 6 | Recombine: map uniforms back to return space through the fitted marginal t CDFs |
| 7 | Validate against empirical data (joint scatter, marginal histograms, Pearson & Kendall's τ) |

## Results

The simulated sample reproduces:

- **Both marginal distributions**, including the heavy tails that a Normal fit would underestimate.
- **The rank dependence** (Kendall's τ), which is the copula-invariant measure and the cleanest sanity check.
- **The Pearson correlation**, as a by-product.

See the notebook for the full comparison plots and the final summary table.

## Getting started

Requires Python 3.10+.

```bash
git clone https://github.com/<your-user>/copulas-extraction-and-combination.git
cd copulas-extraction-and-combination
pip install -r requirements.txt
jupyter notebook Copulas_Extraction_and_Combination.ipynb
```

Yahoo Finance is queried at runtime, so an internet connection is needed the first time.

## Possible extensions

- Gaussian copula baseline to illustrate the tail-dependence gap.
- Generalize to $d > 2$ assets — the Cholesky path already does most of the work.
- Use the simulated joint distribution to compute portfolio **VaR / Expected Shortfall**.
- Semi-parametric marginals (empirical body + Generalized Pareto tails).
- Estimate ρ from Kendall's τ via $\rho = \sin(\pi\tau/2)$ and compare to the normal-scores estimate.

## References

- Sklar, A. (1959). *Fonctions de répartition à n dimensions et leurs marges.*
- Nelsen, R. B. (2006). *An Introduction to Copulas*, 2nd ed., Springer.
- McNeil, Frey, Embrechts (2015). *Quantitative Risk Management*, Ch. 7.

## License

MIT — see `LICENSE`.
