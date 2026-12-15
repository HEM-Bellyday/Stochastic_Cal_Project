# Monte Carlo Pricing of Asian Options

How much does a call option cost when its payoff depends on the average stock price over a year? In a simulation of 50,000 paths, the monthly arithmetic Asian call was worth **6.1559** per unit of stock. The European call with the same strike and maturity was worth **10.4506** by Black–Scholes.

[Read the mathematical paper](European-and-Asian-Calls.pdf) · [Explore the simulation](Asian-vs-European.ipynb) · [View the LaTeX source](European-and-Asian-Calls.tex)

## Why averaging matters

Suppose a stock trades at 98 on the first eleven observation dates and finishes at 110. With a strike of 100, the European call pays 10. The monthly average is 99, so the Asian call pays zero. A late rally affects the two contracts differently because the final price carries only one-twelfth of the weight in the Asian average.

## Pricing results

The base case uses an initial price and strike of 100, a one-year maturity, a continuously compounded risk-free rate of 5%, annual volatility of 20% and no dividends. The 12 equally spaced observations include maturity and exclude the initial price.

| Call | Monte Carlo price | Standard error | 95% confidence interval | Analytical price |
|---|---:|---:|---:|---:|
| Arithmetic Asian | **6.1559** | 0.0382 | [6.0811, 6.2308] | — |
| Geometric Asian | 5.9388 | 0.0370 | [5.8663, 6.0114] | 5.9402 |
| European | 10.3631 | 0.0657 | [10.2344, 10.4918] | 10.4506 |

Both analytical benchmarks fall inside their simulation intervals. Using the same paths for both Asian contracts, the estimated arithmetic premium is **0.2171**, with a paired 95% confidence interval of **[0.2140, 0.2202]**. The arithmetic mean is at least as large as the geometric mean on every path, so the arithmetic call cannot pay less.

## Experiments

Each experiment changes one input while holding the others at their base values.

| Notebook | Question | Finding |
|---|---|---|
| [Convergence](Asian-N-convergence.ipynb) | How much precision do more paths buy? | Increasing the path count from 1,000 to 100,000 reduced the standard error from 0.26415 to 0.02696. |
| [Monitoring frequency](Asian-m-monitoring.ipynb) | What happens when the contract samples prices more often? | The price fell from 6.9294 with quarterly monitoring to 5.7829 with 252 observations. A Brownian bridge matched paths across schedules. |
| [Volatility sensitivity](Asian-vs-European.ipynb) | Which call gained more as volatility rose? | Moving from 20% to 30% raised the arithmetic Asian estimate by 2.3208 and the European analytical price by 3.7807. |

The path count controls **estimation precision**. The observation schedule determines **which contract is priced**. Increasing either number has a different financial meaning.

## Model and estimator

Under the risk-neutral measure, the stock follows geometric Brownian motion. The simulation uses the exact transition between observation dates with independent standard normal shocks.

$$
S_{t_{j+1}}=S_{t_j}\exp\left[\left(r-\frac{\sigma^2}{2}\right)\Delta t+\sigma\sqrt{\Delta t}\,Z_j\right].
$$

For each path, compute the arithmetic average, apply the call payoff and discount to time zero. Averaging the discounted payoffs gives the price estimate.

$$
A_i=\frac{1}{m}\sum_{j=1}^{m}S_{jT/m}^{(i)},\qquad
\widehat C_A=\frac{e^{-rT}}{N}\sum_{i=1}^{N}\max(A_i-K,0).
$$

The confidence intervals measure sampling uncertainty under the model. They exclude uncertainty about volatility, interest rates and the assumptions of continuous stock paths and constant parameters.

## Run locally

From the directory containing the notebooks, run the following commands with Python 3.

```bash
python -m pip install jupyterlab numpy pandas scipy matplotlib
python -m jupyterlab
```

Open `Asian-vs-European.ipynb` and select **Run All Cells**. Each notebook runs independently. The base simulation uses NumPy’s `default_rng(42)` with one path per row.

To reproduce the geometric comparison from the paper, run this additional cell after the base simulation. Here `S` contains the 12 observations on each path, and `A` contains the discounted arithmetic call payoffs.

```python
G = np.exp(np.log(S).mean(axis=1))
geometric = discount * np.maximum(G - K, 0)
assert np.all(A >= geometric - 1e-10)
print("Geometric price, SD, SE, lower and upper limits:", np.round(stats(geometric), 4))
print("Paired premium, SD, SE, lower and upper limits:", np.round(stats(A - geometric), 4))
```

The [paper](European-and-Asian-Calls.pdf) derives the geometric closed form, the European benchmark and the arithmetic pricing recursion. It also explains why the continuous-average PDE describes a different contract from the monthly simulation.

---

**HEM Bellyday** · Data Science and Financial Engineering · Institute of Technology of Cambodia  
Stochastic Calculus for Financial Engineering · Project 2
