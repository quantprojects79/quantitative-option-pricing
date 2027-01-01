# Option Pricing Lab: Monte Carlo, Black-Scholes and the Real Market

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/quantprojects79/quantitative-option-pricing/blob/main/Option_Pricing.ipynb)
![Python](https://img.shields.io/badge/python-3.12%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A hands-on quantitative finance project that builds an option pricer from scratch in Python and then tests whether its assumptions survive contact with real data.

Black-Scholes assumes that stock returns are normally distributed with constant volatility. This project measures how SPY (the S&P 500 ETF) actually behaves over 2015 to 2024, builds a Geometric Brownian Motion (GBM) simulator calibrated to that same data, prices options with Monte Carlo and with the Black-Scholes formula, and finally compares the model's flat volatility with the volatility implied by live SPY option prices.

Everything is vectorized NumPy and runs comfortably on a free Google Colab instance.

## Key findings

1. **Returns are not normal.** Daily SPY log returns have excess kurtosis of 13.6 and skewness of -0.80. The Jarque-Bera test rejects normality decisively (statistic about 19,749, p below machine precision). There were 36 days beyond 3 standard deviations against 6.8 expected under a normal model, and still 15 against 6.1 when 2020 is excluded. The worst day (16 March 2020) was a -10.45 standard deviation move, which a normal model gives a probability of about 7 x 10^-26.
2. **Volatility is not constant.** Rolling 30-day annualized volatility swings between roughly 4% and 83%. Returns are almost uncorrelated, but squared and absolute returns are positively autocorrelated for 30+ lags: big moves cluster in time.
3. **GBM calibrated to the same data reproduces the volatility level and nothing else.** Across 2,000 simulated decades, the real skewness is about 16 simulated standard deviations from the GBM average, the real kurtosis about 141, and none of the 2,000 paths has more than 15 days beyond 3 standard deviations (real: 36). Simulated returns show no volatility clustering.
4. **Monte Carlo and Black-Scholes agree.** All six prices (three strikes, call and put) match within 1.3 standard errors at 10^6 paths. The standard error falls as 1/sqrt(n) (measured log-log slope: -0.52), and put-call parity holds.
5. **Greeks and implied volatility are verified numerically.** Closed-form Greeks match central finite differences, and implied volatility recovers the input volatility to about 5 x 10^-13.
6. **The market prices the failures found in step 1.** Implied volatility on SPY options is far from flat: about 18.3% at 95% moneyness, 13.2% at the money and 10.4% at 105%, against the model's flat 17.7%.

## Project phases

| Phase | What was built | Main result |
|---|---|---|
| 1. Market data | Log returns, annualized volatility, normality tests, volatility clustering diagnostics | Fat tails, negative skew, clustered volatility |
| 2. GBM simulator | Vectorized exact-discretization simulator, calibrated to SPY and validated against theory | GBM misses skewness, kurtosis, 3-sigma counts and clustering |
| 3. Monte Carlo pricing | Risk-neutral pricer for European calls and puts with standard errors | 1/sqrt(n) convergence, put-call parity |
| 4. Black-Scholes | Closed form, with sanity checks at several maturities | Agreement with Monte Carlo within sampling error |
| 5. Greeks and implied volatility | Delta, gamma, vega, theta and rho, plus a Brent-method implied volatility solver | Verified by finite differences and round-trip tests |
| 6. Model vs market | SPY option chain, implied volatility against strike | A pronounced downward skew |

## Results

### Phase 1: the shape of SPY returns (2015-01-02 to 2024-12-31, 2,515 daily returns)

| Statistic | Value |
|---|---|
| Daily / annualized volatility | 1.11% / 17.68% |
| Skewness | -0.80 |
| Excess kurtosis | 13.63 |
| Jarque-Bera statistic | 19,749 (5% critical value is about 6) |
| Days beyond 3 sigma | 36 observed, 6.8 expected (5.3x) |
| Days beyond 3 sigma, excluding 2020 | 15 observed, 6.1 expected (2.5x) |
| Down-side vs up-side exceedances | 25 vs 11 (3.4 each expected) |
| Worst day | 2020-03-16, log return -0.1159 (-10.45 sigma) |
| Best day | 2020-03-24, log return +0.0867 |

Exceedances per year: 2020 has 21, 2022 has 8, 2018 has 4, 2015 has 2, 2016 has 1, and the other years have none. Nine of the ten worst days and eight of the ten best days fall in 2020.

<p align="center">
  <img src="figures/returns_histogram.png" width="48%" alt="Histogram of daily returns with a normal curve, linear and log scale">
  <img src="figures/qq_plot.png" width="48%" alt="Q-Q plot of daily returns against the normal distribution">
</p>

<p align="center">
  <img src="figures/rolling_volatility.png" width="48%" alt="Rolling 30-day volatility">
  <img src="figures/acf_real.png" width="48%" alt="Autocorrelation of returns, squared returns and absolute returns">
</p>

<p align="center">
  <img src="figures/exceedances_per_year.png" width="48%" alt="Days beyond 3 sigma per year">
</p>

The autocorrelation panels show the signature of volatility clustering: returns are nearly uncorrelated, while squared and absolute returns stay significantly positive over many lags.

### Phase 2: can GBM reproduce this?

The simulator uses the exact discretization

$$S_{t+\Delta t} = S_t \exp\!\left[\left(\mu - \tfrac12\sigma^2\right)\Delta t + \sigma\sqrt{\Delta t}\,Z\right], \qquad Z \sim N(0,1),$$

with sigma = 17.68% from the data and mu chosen so that the model's expected log return matches the data (mu is about 13.8%, which includes the sigma^2/2 correction). The comparison below uses 2,000 simulated paths of 2,515 steps each, with seed 1234.

| Statistic | Real SPY | GBM (mean, spread across paths) | Real vs GBM |
|---|---|---|---|
| Skewness | -0.800 | -0.0002, 0.049 | about -16 spreads |
| Excess kurtosis | 13.63 | -0.006, 0.097 | about +141 spreads |
| Days beyond 3 sigma | 36 | 6.7, 2.5 (max 15) | about +12 spreads |
| Annualized volatility | 17.68% | 17.68%, 0.25 points | 0 (calibrated) |

The volatility match is by construction, since sigma was estimated from the same data. The other rows were not tuned, and the real values lie far outside anything GBM produces.

Simulator validation against theory, using the final prices of the 2,000 paths: mean log growth 1.244 against 1.223 predicted (+1.7 standard errors), standard deviation 0.572 against 0.559 (+1.5 standard errors). Both gaps are consistent with one slightly high draw rather than a bug.

<p align="center">
  <img src="figures/gbm_paths_vs_real_log.png" width="48%" alt="20 simulated GBM paths against the real SPY path, log scale">
  <img src="figures/exceedances_gbm_vs_real.png" width="48%" alt="Histogram of 3-sigma exceedance counts across 2000 GBM paths with the real SPY count marked">
</p>

<p align="center">
  <img src="figures/acf_real_vs_gbm.png" width="48%" alt="Autocorrelation of real and simulated returns and squared returns">
  <img src="figures/volatility_real_vs_gbm.png" width="48%" alt="Rolling annualized volatility, real SPY against two simulated paths">
</p>

### Phases 3 and 4: Monte Carlo against Black-Scholes

Setup: one-year European options, spot S0 = 572.92 (the last adjusted close in the sample), risk-free rate 4%, sigma = 17.68%, 10^6 Monte Carlo paths. The risk-neutral simulation replaces the real-world drift mu with the risk-free rate r.

| Strike | Type | Monte Carlo | Std. error | Black-Scholes | z-score |
|---|---|---|---|---|---|
| 515.63 (0.9 S0) | call | 88.45 | 0.088 | 88.37 | +0.91 |
| 572.92 (S0) | call | 51.86 | 0.073 | 51.80 | +0.85 |
| 630.21 (1.1 S0) | call | 27.27 | 0.055 | 27.22 | +0.95 |
| 515.63 (0.9 S0) | put | 10.83 | 0.026 | 10.86 | -1.21 |
| 572.92 (S0) | put | 29.29 | 0.045 | 29.34 | -1.12 |
| 630.21 (1.1 S0) | put | 59.74 | 0.064 | 59.80 | -0.94 |

All z-scores are inside plus or minus 2. They share a sign pattern because every price comes from the same set of draws, whose sample mean of the terminal price happens to be 0.02% above its theoretical value.

Further checks:

- **Convergence:** the standard error of the at-the-money call falls as n^-0.52 from 10^2 to 10^6 paths (theory: n^-0.5).
- **Put-call parity:** C - P matches S0 - K e^(-rT) to within 1.10 standard errors at all three strikes. The standard error is taken on the path-by-path difference.
- **Different maturity:** at T = 0.5 the Monte Carlo price is 34.347 (standard error 0.049) against a Black-Scholes price of 34.305 (z = +0.86). This test is what catches errors in the time scaling of the formula, which are invisible at T = 1.
- **Black-Scholes parity:** C - P - (S0 - K e^(-rT)) is about 10^-14.

Sensitivity of the Black-Scholes call price to volatility:

| Strike | sigma = 0.10 | sigma = 0.1768 | sigma = 0.30 |
|---|---|---|---|
| 0.9 S0 | 79.24 | 88.37 | 109.71 |
| S0 | 35.40 | 51.80 | 78.80 |
| 1.1 S0 | 10.71 | 27.22 | 55.15 |

<p align="center">
  <img src="figures/mc_se_convergence.png" width="48%" alt="Monte Carlo standard error against number of paths, log-log">
  <img src="figures/bs_call_vs_spot.png" width="48%" alt="Black-Scholes call value against stock price with the payoff at expiry">
</p>

### Phase 5: Greeks and implied volatility (at the money, T = 1)

| | Delta | Gamma | Vega | Theta | Rho |
|---|---|---|---|---|---|
| Call | 0.6235 | 0.003748 | 217.52 | -31.44 | 305.41 |
| Put | -0.3765 | 0.003748 | 217.52 | -9.43 | -245.05 |

Vega is per unit of sigma (divide by 100 for one volatility point), theta is per year, and rho is per unit of the interest rate. Each closed-form Greek was checked against a central finite difference of the pricing function, and all agree to better than one part in 10^7. The implied volatility solver (Brent's method, with no-arbitrage bound checks) recovers sigma = 0.25 from prices across 18 call and put strikes with a maximum error of 5 x 10^-13.

<p align="center">
  <img src="figures/greeks.png" width="90%" alt="Call delta, gamma and vega against stock price">
</p>

### Phase 6: model against the market

Implied volatilities were computed from the mid price of out-of-the-money SPY options (puts below spot, calls above) for the expiry closest to 45 days away, using the last available close as spot.

| Quantity | Value |
|---|---|
| Spot | 738.58 (close of 2026-12-28) |
| Expiry | 2027-02-19 (T = 0.140 years) |
| Options used | 58, covering K/S from 0.81 to 1.19 |
| Risk-free rate | 4% (a round number, see limitations) |
| Implied volatility at 95% / 100% / 105% moneyness | 18.3% / 13.2% / 10.4% |
| Skew (95% minus at-the-money) | 5.1 points |
| Historical volatility used by the model | 17.7%, flat across strikes |
| Mean difference from Yahoo's own implied volatility | 1.4 points |

<p align="center">
  <img src="figures/implied_vol_smile.png" width="70%" alt="SPY implied volatility against moneyness with the model's flat historical volatility">
</p>

The model predicts a flat line. The market curve slopes steeply upward toward low strikes, which means out-of-the-money puts are priced at much higher volatility than at-the-money options. This is consistent with the heavy left tail and negative skew measured in Phase 1. The model's flat line sits in the middle of the curve rather than above or below it, so a single volatility number cannot match both wings. There is a visible step at moneyness 1.0, where the data switches from puts to calls; it reflects the simplifications listed below.

## Repository layout

```
quantitative-option-pricing/
├── Option_Pricing.ipynb    # the full project, runs top to bottom
├── figures/                # plots used in this README
├── requirements.txt
├── LICENSE
└── README.md
```

## How to run

**Google Colab (easiest):** click the badge at the top. All dependencies are preinstalled except possibly `yfinance`; run `!pip install yfinance` in a first cell if the import fails.

**Locally:**

```bash
git clone https://github.com/quantprojects79/quantitative-option-pricing.git
cd quantitative-option-pricing
pip install -r requirements.txt
jupyter notebook Option_Pricing.ipynb
```

Notes:

- Use **Python 3.12 or newer**. Some f-strings in the notebook reuse double quotes inside the expression, which older versions reject.
- Run the cells **in order from the top**. Later cells reuse variables such as `ann_volatility`, `S0` and `r`.
- The notebook needs an internet connection: Phases 1 to 5 download SPY history, and Phase 6 downloads a live option chain.
- Seeds are fixed (`1234`) for all simulations.

## Methods in brief

- **Returns and volatility:** log returns on adjusted close prices, sample standard deviation with the n-1 correction, annualized by sqrt(252).
- **Normality tests:** histogram with fitted normal (linear and log axes), Q-Q plot, skewness, excess kurtosis, and the Jarque-Bera test, which is also recomputed from its formula as a check.
- **Clustering:** counts of 3-sigma days by year, rolling 30-day volatility, and autocorrelation functions of returns, squared returns and absolute returns.
- **GBM:** closed-form discretization, fully vectorized with `cumsum` over a single array of normal draws.
- **Monte Carlo pricing:** terminal prices under the risk-neutral measure (drift r), discounted mean payoff, standard error from the sample standard deviation of discounted payoffs, and 95% intervals as plus or minus 1.96 standard errors.
- **Black-Scholes:** closed form for European calls and puts, checked against deep in-the-money, tiny-volatility and different-maturity cases.
- **Greeks:** closed-form expressions, each verified by central finite differences.
- **Implied volatility:** Brent root-finding on the Black-Scholes price, returning NaN when the price violates no-arbitrage bounds.

## Limitations

- **One asset and one decade.** All statistics come from SPY over 2015 to 2024, a period containing the 2020 crash. Kurtosis in particular is sensitive to a handful of days.
- **Dividends are ignored.** SPY pays dividends, and the Black-Scholes implementation has none. This shifts implied volatilities slightly.
- **European formulas, American options.** SPY options can be exercised early. Black-Scholes prices European options, so implied volatilities from the market are approximate, mainly for puts.
- **Rounded interest rate.** The risk-free rate is a fixed 4% rather than a market rate.
- **Historical against implied volatility.** The model's 17.7% is a ten-year realized figure that includes 2020, while the smile reflects the market's expectation for one expiry on one day. The comparison shows what the model assumes against what the market prices; it is not the same quantity measured twice.
- **Different spot levels in Phases 3 to 5 and Phase 6.** Phases 3 to 5 price options at the last adjusted close in the historical sample (a modelling exercise). Phase 6 uses the live spot. Because the market comparison is made in implied volatility against moneyness, the level difference does not affect it.
- **Single seed.** Simulations use one fixed seed. The validation checks show the resulting sampling error is within the expected range.
- **Mid prices from Yahoo Finance.** Quotes for illiquid strikes can be noisy.

## Reproducibility

Market data comes from Yahoo Finance through `yfinance` at the moment the notebook runs, so some numbers can drift slightly between runs:

- Adjusted close prices are restated whenever a dividend is paid, so Phase 1 to 5 results can differ in the third or fourth decimal place over time.
- Phase 6 depends on the day and time of the run (spot, expiry and quotes). The figures above come from a run in late December 2026. The notebook saves its inputs for that phase to `spy_otm_chain.csv` and `spy_snapshot.txt` when it runs.

## References

- Black, F. and Scholes, M. (1973). The Pricing of Options and Corporate Liabilities. *Journal of Political Economy*, 81(3), 637-654.
- Merton, R. C. (1973). Theory of Rational Option Pricing. *Bell Journal of Economics and Management Science*, 4(1), 141-183.
- Cont, R. (2001). Empirical properties of asset returns: stylized facts and statistical issues. *Quantitative Finance*, 1(2), 223-236.

## License

MIT. See [LICENSE](LICENSE).

## Author

Pranjal Chakraborty ([@quantprojects79](https://github.com/quantprojects79))
