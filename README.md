# Abigail Ray || ECON 3916 || Decomposing Economic Time Series

## Objective
I broke U.S. retail sales and real GDP into trend, seasonal and residual parts, tested GDP for stationarity, and looked for structural breaks in GDP growth.

## Methodology
- Pulled two series from FRED with `fredapi`: U.S. retail sales, not seasonally adjusted (RSXFSN, 321 months from January 2000), and quarterly real GDP (GDPC1, from 1990).
- Ran a classical multiplicative decomposition of retail sales with `seasonal_decompose` (period 12). It uses a centred 12-month moving average as the trend.
- Ran STL on log retail sales with `robust=True`, so outliers like the 2020 shock don't bend the trend.
- Tested GDP for stationarity with the ADF and KPSS tests, and read the result off the 2x2 decision table at the 5% level.
- First-differenced GDP and ran both tests again.
- Used PELT from `ruptures` to find structural breaks in quarterly GDP growth (in percent), with an `rbf` cost model and a penalty of 1. I also tried penalties of 0.5 and 2 to see how the number of breaks changed.
- Wrote `seasonal_index()`, a pandas function that rebuilds the classical seasonal factors: the series divided by its centred trend, averaged by calendar month, then rescaled so the twelve factors average 1. It matched `seasonal_decompose` exactly.
- Bonus: ran STL and PELT on Boston Case–Shiller home prices.

## Key Findings
- **Seasonality grows with the trend.** The seasonal swings in retail sales get bigger as sales grow, so I used a multiplicative model. December's seasonal factor was 1.1466, about 15% above trend because of holiday shopping. The lowest month was February at 0.8886.
- **STL leaves the COVID shock in the residual.** STL's residual standard deviation was 0.0237, against 0.0204 for classical. Because `robust=True` keeps the 2020 drop from pulling the trend down, the whole shock shows up in the residual. STL's seasonal pattern also shifts slowly over the years, while the classical one repeats exactly.
- **GDP has a unit root.** In levels, the 2x2 table said *non-stationary: difference it* (ADF p = 0.9951, KPSS p = 0.0100). After first-differencing, it said *stationary: model it as it is* (ADF p = 0.0000, KPSS p = 0.1000). That makes real GDP I(1). The biggest drop in the differenced series is 2020 Q2, the COVID lockdowns.
- **PELT found four breaks in GDP growth:** 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01. These line up with the early-1990s recession, the end of the dot-com boom, the COVID crash and the recovery after it. With a penalty of 0.5 PELT found 14 breaks, and with a penalty of 2 it found none. The penalty trades how closely the breaks follow the data against how simple the model stays.
- **December's peak has shrunk.** My `seasonal_index()` gave a December factor of 1.1637 for 2000–2009 and 1.1274 for 2015–2024. The holiday spike is smaller relative to the rest of the year than it used to be.
- **Bonus, Boston home prices:** the STL trend speeds up after 2020. The 2008 crisis hurt the trend more than the pandemic did: prices fell for several years after 2008, while 2020 was only a short blip. PELT's breaks mostly line up with 2008 and 2020.
