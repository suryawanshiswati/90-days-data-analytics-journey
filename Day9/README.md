# Probability Distributions in Python

Hands-on statistical modeling and exploratory data analysis demonstrating core discrete and continuous probability distributions using Python (`pandas`, `numpy`, `scipy.stats`, `matplotlib`).

## Notebooks Included

1. **Binomial Distribution (`01_binomial_distribution_titanic.ipynb`)**
   - **Dataset:** Titanic Passenger Survival (`n = 891`)
   - **Concepts:** Empirical probability estimation ($\hat{p} = 0.3838$), manual vs. SciPy PMF calculation, CDF threshold probabilities, and 10,000-trial Monte Carlo simulation validation.

2. **Normal Distribution (`02_normal_distribution_restaurant_tips.ipynb`)**
   - **Dataset:** Restaurant Tips (`total_bill`, $\mu = \$19.79, \sigma = \$8.90$)
   - **Concepts:** Continuous PDF curve fitting, Empirical Rule (68–95–99.7) check, interval probabilities via CDF, Z-score outlier detection ($|Z| > 2$), and Q-Q plot skewness diagnostics.

3. **Poisson Distribution (`03_poisson_distribution_nyc_taxi.ipynb`)**
   - **Dataset:** NYC Taxi Pickups (`6,433` trips across `743` hourly intervals)
   - **Concepts:** Time-series resampling with zero-pickup hours, arrival rate estimation ($\lambda = 8.65$ pickups/hour), 24-hour rolling demand trend, Variance-to-Mean dispersion check, PMF, and CDF/survival function tail probabilities.

## Tech Stack
- Python 3
- Pandas & NumPy
- SciPy (`scipy.stats`)
- Matplotlib & Seaborn
