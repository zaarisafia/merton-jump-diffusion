# Option pricing with the Merton jump-diffusion model

Pricing a European call when the asset price can jump. We compare a Monte Carlo simulation with Merton's semi-analytical formula, then measure how jumps change the price and the delta compared with Black-Scholes.

Academic project by Safia Zaari Jabri, Elsa Catteau and Katell Nio, for the *Numerical Methods for Option Pricing* course at Polytech Nice Sophia (2026-2027).

## Why Merton?

Black-Scholes assumes that prices move continuously. In real markets, prices sometimes jump after unexpected news. Merton (1976) adds random jumps, driven by a Poisson process, to the usual Brownian motion.

![Simulated paths](figures/paths.png)

## Main results

Parameters: S₀ = 53.92, K = 55.17, T = 5 years, r = 2%, σ = 15%, λ = 1 jump per year, μ_J = -0.05, δ_J = 0.10.

| Method | Call price |
|---|---|
| Black-Scholes (no jumps) | €9.0950 |
| Merton, semi-analytical formula | €10.6611 |
| Merton, Monte Carlo (2 million simulations) | €10.6622 ± 0.0321 (99% confidence) |

- **Validation:** the formula price is inside the Monte Carlo confidence interval.
- **Convergence:** the measured error decreases with a slope of -0.48 on a log-log scale, close to the theoretical -0.5 (error in 1/√N).
- **Speed:** 2 million simulations take about 0.3 seconds, because the final price is drawn directly with NumPy arrays instead of step by step.

![Monte Carlo convergence](figures/convergence.png)

**About the price difference:** both models use the same σ = 15%, so jumps add variance on top of it. The total volatility under Merton is about 18.7%, and this extra variance is what makes the call more expensive here.

**Effect on the delta:** with these parameters, jumps increase the delta when the spot price is low and decrease it when the spot price is high.

![Delta](figures/delta.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook merton_pricing.ipynb
```

The notebook also covers the distribution at maturity and the price sensitivity to each jump parameter.

## Limitations

- The parameters are chosen, not calibrated on market data.
- We only price a European call, with one strike and one maturity.
- Volatility and jump intensity are constant. A next step would be the Bates model, which adds stochastic volatility.

## Reference

R. C. Merton, "Option pricing when underlying stock returns are discontinuous", *Journal of Financial Economics*, 1976.
