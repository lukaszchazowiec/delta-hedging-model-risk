# Delta-Hedging Simulation & Model Risk Analysis (BSM vs. Merton Jump-Diffusion)
 
> *A quantitative simulation engine evaluating discrete Black-Scholes-Merton (BSM) delta-hedging performance, and tail-risk degradation under discontinuous jump-diffusion regimes.*

---

## 📋 Table of Contents
1. [Project Overview & Objectives](#1-project-overview--objectives)
2. [Mathematical Framework](#2-mathematical-framework)
3. [Simulation Architecture & Parameters](#3-simulation-architecture--parameters)
4. [Empirical Results & Analysis](#4-empirical-results--analysis)
   - [4.1 Baseline Pricing & Seed Stability (GBM)](#41-baseline-pricing--seed-stability-gbm)
   - [4.2 Rebalancing Frequency Sensitivity](#42-rebalancing-frequency-sensitivity)
   - [4.3 Model Misspecification: GBM vs. Merton Jump-Diffusion](#43-model-misspecification-gbm-vs-merton-jump-diffusion)
5. [Key Takeaways & Risk Management Implications](#5-key-takeaways--risk-management-implications)
6. [Repository Structure & Usage](#6-repository-structure--usage)
7. [Future Extensions](#7-future-extensions)

---

## 1. Project Overview & Objectives
* **Primary Objective:** *Testing the robustness of continuous-time BSM delta-hedging assumptions in discrete time and under jump risk.*
* **Key Questions Investigated:**
  1. How sensitive is discrete hedging P&L to Monte Carlo seed selection and rebalancing intervals?
  2. What happens to the hedging P&L distribution (skewness, kurtosis, VaR, CVaR) when the true underlying asset follows a Merton Jump-Diffusion process while the trader hedges using standard BSM delta?
  3. How volatility misspecification impacts P&L
  4. How significant are transactional costs, especially at higher rebalance frequencies

---

## 2. Mathematical Framework

### Underlying Asset Dynamics
* **Geometric Brownian Motion (GBM):**
  $$dS_t = \mu S_t \, dt + \sigma S_t \, dW_t$$
* **Merton Jump-Diffusion (MJD):**
  $$\frac{dS_t}{S_{t^-}} = (\mu - \lambda \kappa) \, dt + \sigma \, dW_t + (J - 1) \, dN_t$$
  where $N_t \sim \text{Poisson}(\lambda t)$, $\ln J \sim \mathcal{N}(\mu_J, \delta^2)$, and $\kappa = \mathbb{E}[J - 1] = e^{\mu_J + \frac{1}{2}\delta^2} - 1$.

### Hedging Strategy
* **Target Instrument:** European Call Option ($S_0 = 100$, $K = 100$, $T = 1.0$, $r = 5\%$, $\sigma = 20\%$).
* **Delta-Neutral Portfolio:** At each rebalancing timestamp $t_i$, the portfolio holds $\Delta_{t_i} = \Phi(d_1)$ shares of the underlying asset and finances the position via a risk-free money market account.

> **[Interpretation / Methodology Note]:**  
> *BSM delta fails to neutralize higher-order Greeks-such as Gamma, Vanna, and Volga-as well as jump discontinuities, because delta hedging is strictly a first-order replication rule. It removes only linear exposure to infinitesimal spot moves ($\Delta \cdot \delta S$), leaving the hedged portfolio exposed to spot curvature, spot–volatility cross-sensitivities, volatility convexity, and non-local price gaps. Under discrete rebalancing, volatility misspecification, or jump regimes, replication errors can become biased and accumulate rather than averaging to zero.*

---

## 3. Simulation Architecture & Parameters

| Parameter | Baseline (GBM) | Model Risk Comparison (GBM vs. MJD) | Description |
| :--- | :---: | :---: | :--- |
| **Initial Spot ($S_0$) / Strike ($K$)** | $100 / 100$ | $100 / 100$ | At-the-money European Call |
| **Risk-Free Rate ($r$)** | $5.0\%$ | $5.0\%$ | Continuous compounding rate |
| **Diffusion Volatility ($\sigma$)** | $20.0\%$ | $20.0\%$ | Annualized volatility |
| **Time Horizon ($T$)** | $1.0\text{ yr}$ | $1.0\text{ yr}$ | Option maturity |
| **Monte Carlo Paths ($M$)** | $10,000$ | $5,000$ | Number of simulated price trajectories |
| **Time Steps ($N$) & Rebalancing** | $1,008$ (every 21 steps) | $252$ (daily) | Discretization and hedge frequency |

---

## 4. Empirical Results & Analysis

### 4.1 Baseline Pricing & Seed Stability (GBM)
* **Theoretical BSM Call Price:** `$10.45`
* **Seed Sensitivity Summary (8 Seeds):** Mean P&L spans from `-0.0155` to `+0.0146`, with P&L standard deviation tightly bounded between `0.96` and `0.99`.

> **Seed Stability & Discretization Error:**  
> *Across all 8 seeds, the mean P&L stays tightly centered near zero (-0.0155 to +0.0146), showing that the BSM delta hedge is unbiased under a correctly specified GBM with no transaction costs-random over- and under-hedging errors cancel out on average. Meanwhile, the standard deviation remains stable around 0.96-0.99 because discrete rebalancing prevents delta from tracking spot curvature continuously, leaving residual Gamma noise on each path that only vanishes as $\Delta t \to 0$. The tight range across seeds confirms this spread is a structural discretization effect rather than seed noise.*

---

### 4.2 Rebalancing Frequency Sensitivity
* **Daily Rebalancing ($N=252$):** $\sigma_{\text{P\&L}} \approx 1.90$
* **Sub-Daily / Higher-Granularity Grid ($N=1,008$, rebalanced every 21 steps):** $\sigma_{\text{P\&L}} \approx 0.98$

> **Variance Reduction vs. Practical Constraints]:**  
> *Rebalancing more often cuts hedging error, but with shrinking returns-and eventually fees cost more than the risk we remove. Under standard diffusion assumptions, typical hedging error shrinks as $\sqrt{\Delta t}$ (for example, hedging 4× as often only cuts typical error by 2×), while trading costs grow as we trade more.*

---

### 4.3 Model Misspecification: GBM vs. Merton Jump-Diffusion
The table below summarizes terminal hedging P&L metrics when hedging with a misspecified BSM model ($\sigma = 20\%$) across three true market regimes ($M = 5,000$, $N = 252$):

| True Regime | Jump Parameters | Mean P&L | Std Dev | Skewness | Excess Kurtosis | VaR (95%) | CVaR (99%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **GBM (Baseline)** | $\lambda = 0$ | `+0.039` | `1.90` | `-0.37` | `1.89` | `-3.07` | `-6.62` |
| **Merton (Moderate)** | $\lambda=3, \mu_J=-0.02, \delta=0.05$ | `-0.773` | `2.31` | `-0.97` | `3.04` | `-4.89` | `-9.89` |
| **Merton (Stress)** | $\lambda=5, \mu_J=-0.05, \delta=0.10$ | `-4.615` | `4.77` | `-1.51` | `3.53` | `-14.02` | `-24.77` |

> **[Your Analysis — Tail Risk & Unhedgeable Jump Exposure]:**  
> 1. **Negative Drift in Mean P&L:** *Delta hedging only cancels first-order spot moves and cannot rebalance through a jump. Under the stress regime ($\lambda = 5, \mu_J = -0.05, \delta = 0.10$), downward gaps add unpriced jump variance on top of the hedge's assumed $\sigma = 20\%$, so the short-gamma book consistently pays out more curvature loss than its theta covers—driving Mean P&L from +0.039 down to -4.615.*  
> 2. **Skewness & Leptokurtic Tails:** *Frequent negative jumps stretch the left tail and produce extreme outliers. Skewness deepens from -0.37 to -1.51 and excess kurtosis climbs from 1.89 to 3.53, meaning the P&L distribution becomes heavily left-skewed with much fatter tails than a normal/GBM assumption predicts.*  
> 3. **Extreme Loss Amplification:** *99% CVaR jumps ~3.7× (from -6.62 to -24.77), outpacing the ~2.5× rise in standard deviation (1.90 to 4.77). This shows that variance- or normal-based risk limits understate tail exposure, so capital allocation and stress testing should rely on tail metrics (CVaR/ES) and explicit jump scenarios rather than simple volatility shocks.*

---

## 5. Key Takeaways & Risk Management Implications
* **Takeaway 1 (Limitations of Local Hedging):** Dynamic delta-hedging is a *local* strategy that only neutralizes small, continuous price moves ($\Delta \Delta S$). In jump-prone markets, it cannot rebalance *through* discontinuous gaps, leaving short-gamma positions exposed to structural negative P&L drift and unhedgeable tail losses—even if the hedge is updated frequently.
* **Takeaway 2 (Static vs. Dynamic Hedging):** Because dynamic replication breaks down during sudden gaps (and incurs high transaction costs as $\Delta t \to 0$), jump risk is typically managed with *static* or *semi-static* overlays—such as holding out-of-the-money (OTM) puts for direct crash/gamma protection—or by pricing in an implied volatility markup (volatility skew/risk premium) upfront to compensate for unpriced jump variance.
* **Takeaway 3 (Model Governance):** Relying on Gaussian or GBM-based assumptions systematically underestimates extreme tail risk, as demonstrated by the surge in excess kurtosis (`1.89` to `3.53`), negative skewness (`-0.37` to `-1.51`), and 99% CVaR (`-6.62` to `-24.77`) under stress. Sound model governance therefore requires pairing VaR/CVaR metrics with explicit jump-diffusion stress scenarios and conservative model-risk capital buffers rather than simple volatility shocks.
---

## 6. Repository Structure & Usage
```text
├── notebooks/
│   └── delta_hedging_bsm.ipynb    # Core simulation, diagnostics, and visualization
├── src/                           # (Optional) Modular pricing & path generators
├── results/                       # Saved P&L distributions and summary tables
└── README.md
```

### Quickstart
```bash
# Clone the repository
git clone https://github.com/yourusername/bsm-delta-hedging.git
cd bsm-delta-hedging

# Install dependencies
pip install numpy scipy pandas matplotlib jupyter

# Launch notebook
jupyter notebook
```
