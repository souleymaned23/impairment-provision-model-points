# Impairment Provision and Model Points

**Can an insurer replace a ten-asset portfolio with a single representative asset without distorting its provision or its Value at Risk?**

This project uses Monte Carlo to estimate the French provision for durable impairment (PDD, *provision pour dépréciation durable*) under stochastic interest rates, then measures the accuracy of a *model point* approximation.

🇬🇧 [English notebook](Impairment_Model_Points_english.ipynb) · 🇫🇷 [Notebook français](PDD_Model_Points_français.ipynb)

*The notebooks focus on the method, the results and their interpretation. The calculation code is not included.*

## Key Results

| Measure | Asset by asset | Model point | Gap |
|---|---|---|---|
| Provision, 1 year | 174.2 | 111.9 | **-36%** |
| Provision, 10 years | 713.3 | 530.5 | **-26%** |
| 99.5% VaR, 1 year | 887.6 | 897.7 | **+1.1%** |
| 99.5% VaR, 5 years | 1,496.5 | 1,483.5 | **-0.9%** |

**Main takeaway:** the model point is 7 to 8 times faster and accurate in the tail, but strongly underestimates the average provision. It must be validated for each risk measure.

![Convergence of the naive and Brownian bridge methods](images/02_convergence.png)

*The Brownian bridge method (red) is stable from 10 steps per year, while the naive method (blue) needs several hundred.*

## Model

$$
\frac{dS_t}{S_t}=r_t\,dt+\sigma\,dW_t,\qquad dr_t=\gamma(b-r_t)\,dt+\sigma_r\,dW_t^r,\qquad \mathrm{corr}(dW,dW^r)=\rho_r
$$

A loss is recorded when the final price falls below 80% of the purchase price and the price stayed below the purchase price during the second half of the year.

## Methodology

1. Joint simulation of the asset and a Vasicek short rate
2. Brownian bridge correction for barrier crossings between time steps
3. Path-by-path update of the book value over 1 to 15 years
4. Vega, Rho and Delta with common random numbers
5. Ten correlated assets simulated with a Cholesky decomposition
6. Analytical construction of the model point, then comparison on the provision and VaR

## Limitations

- Results are based on a single randomly drawn portfolio with positive correlations.
- VaR is computed under the risk-neutral measure, not the real-world measure.

## Skills Demonstrated

Insurance ALM · Provisioning · Model points · Monte Carlo · Brownian bridge · Barrier-type payoffs · Greeks · Value at Risk · Correlation modelling

## Technologies

Python · NumPy · Pandas · Matplotlib

## Résumé en français

Estimation par Monte-Carlo de la provision pour dépréciation durable d'un portefeuille de dix actifs corrélés, avec un taux de Vasicek et une correction par pont brownien. Le model point est 7 à 8 fois plus rapide et reste à moins de 3 % de la VaR, mais il sous-estime la provision moyenne de 26 à 36 %. Il faut donc le valider pour chaque mesure de risque.

## Author

*Group project carried out during the MSc. Co-authors to be credited.*

**Souleymane Diabate**

MSc Probability and Finance (El Karoui)

Sorbonne Université
