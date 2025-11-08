# Modeling Volatility Smiles: SABR Calibration and Barrier Option Pricing

### Overview
This project develops an end-to-end quantitative finance pipeline for modeling, calibrating, and simulating volatility surfaces.  
Real SPY option data are used to estimate parameters of the **SABR stochastic volatility model**, and the calibrated model is then used to simulate price paths and price a **path-dependent up-and-out call option** via Monte Carlo simulation.

### Methodology
1. **Data Collection:** Real SPY option chains are downloaded using `yfinance`.  
2. **Implied Volatility Computation:** Mid-market prices are converted to implied volatilities via Black–Scholes inversion.  
3. **SABR Calibration (β = 1):** Hagan’s closed-form approximation is used to fit α (vol level), ρ (correlation), and ν (vol-of-vol) per maturity through nonlinear least squares.  
4. **Monte Carlo Simulation:** The calibrated parameters are used to simulate correlated SABR price–volatility paths under the risk-neutral measure.  
5. **Barrier Option Pricing:** Payoffs for an up-and-out call (barrier \( B = 1.05 S_0 \)) are computed, discounted, and averaged to estimate the option’s fair price.

### Results
- **Calibrated trends:** α increases slightly with maturity, ν decreases, and ρ ≈ −0.7, consistent with typical equity index smiles.  
- **Monte Carlo pricing:** For the shortest maturity, ≈18.8 % of simulated paths hit the barrier.  
  - Vanilla call price ≈ **13.39**  
  - Up-and-out barrier call price ≈ **7.72**  
  The barrier removes upside scenarios, reducing the option value by roughly half.

### Files
- `notebook_phase1_realdata.ipynb` — Full Jupyter notebook (Phase 1 + Phase 2).  
- `spy_real_surface_slice.csv` — Cleaned SPY option data with implied volatilities.  
- `sabr_params_beta1.csv` — Calibrated SABR parameters per expiry.  

### How to Run
Requires Python 3.10+ and the packages: `numpy`, `pandas`, `matplotlib`, `scipy`, and `yfinance`.  
Run all cells sequentially in the notebook to reproduce the results and figures.

### Learning Outcomes
This project connected theoretical stochastic-volatility modeling with practical market data analysis.  
It strengthened understanding of volatility smiles, numerical calibration, and Monte Carlo pricing, while reinforcing applied Python and vectorization skills relevant to quantitative finance workflows.
