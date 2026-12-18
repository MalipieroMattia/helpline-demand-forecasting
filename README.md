# Forecasting a helpline's call volume through structural breaks

A time series study of monthly calls to Spain's 016 helpline for violence against women, from
March 2011 to March 2026. The series has a clear yearly pattern, and it has also been through a
pandemic lockdown, an expansion of the service in 2021 and a change in what the statistics count
in 2022.

The project compares four forecasting models and asks two questions. How do standard forecasting
models perform on this series? And how do they respond to disruptions and changes to the service?
The same questions come up for any operational series, such as demand, contacts or transactions,
after a shock or a change of definition.

![Monthly calls to the 016 helpline, 2011 to 2026, with the events that shaped the series](figures/calls-overview.png)

## Findings

1. **The best model is not fixed. It shifts with the distance from the break.** ETS, which adapts
   quickly, forecasts best while the series is still settling (RMSE 0.096 against 0.156 for
   SARIMA at origins near the break, log scale). SARIMA overtakes it once the regime stabilises
   (0.073 against 0.084). After that the top models converge.
2. **The break was tested for, not assumed.** A sup-F test rejects parameter constancy
   (sup-F = 28.27, p = 2.3 × 10⁻⁵) and dates the dominant break to early 2021, about a year before
   the January 2022 change in the published statistics. Step indicator saturation flags the same
   early-2021 transition.
3. **A better fit to the past did not give better forecasts.** The model that encodes the break as
   a permanent level shift fits the past well and extrapolates poorly. It is the worst of the four
   on the hold-out and in cross-validation.
4. **Forecast.** For April 2026 to March 2027 the models project between roughly 121,000 calls
   (SARIMA) and 130,000 calls (ETS).

![Forecast error of four models at near-break, early-stable and stable forecast origins](figures/cv-by-period.png)

## Data

Monthly counts of pertinent calls to 016 (calls about violence against women, phone channel only)
for Spain: 181 observations. The file comes from the Instituto Canario de Estadística (ISTAC),
which republishes the national series. Source details and reuse conditions are in
[`data/README.md`](data/README.md).

## Method

| Step | What was done |
|---|---|
| Exploration | Time plot, seasonal plot, STL decomposition, ACF and PACF. Calls peak in August and are lowest in February. |
| Transformation | Box-Cox by profile log-likelihood: λ̂ = 0.15 with a 95% interval of [−0.44, 0.75]. The interval contains 0, so the models use log(Calls). |
| Stationarity | ADF, KPSS and Zivot–Andrews tests. One non-seasonal difference, no seasonal difference. |
| Structural breaks | Sup-F (QLR) test for a break at an unknown date, general-to-specific (GETS) selection over pre-specified interventions, and step indicator saturation (SIS). |
| Training sample | Check of whether restricting the training window to data after the break improves the forecast. It does not. |
| Models | Four specifications on log(Calls) (table below). |
| Evaluation | A 15-month hold-out, then rolling-origin cross-validation: 13 origins, 12 steps ahead, models re-estimated at every origin, paired t-tests across origins. |

## Models

| Model | Specification | Treatment of the breaks |
|---|---|---|
| `ets` | ETS(M,N,A), selected automatically | Not modelled. The level is updated every month (α ≈ 0.88). |
| `sarima` | SARIMA(1,1,1)(2,0,0)[12], selected by AICc with exhaustive search | Not modelled. The series is differenced once. |
| `arimax_d1` | The same SARIMA structure with intervention dummies | A step at January 2022, a pulse at August 2016 and pulses at March, April and May 2020. |
| `arimax_level` | AR(1)-SAR(2) process in levels around the same dummies | The series is treated as stationary once the January 2022 step is included. |

## Results

**Hold-out, January 2025 to March 2026.** Errors on the log scale.

| model | RMSE | MAE | MAPE |
|---|---:|---:|---:|
| sarima | 0.0981 | 0.0866 | 0.944 |
| arimax_d1 | 0.0989 | 0.0872 | 0.951 |
| ets | 0.146 | 0.118 | 1.28 |
| arimax_level | 0.192 | 0.166 | 1.81 |

![Hold-out forecasts of the four models against actual calls](figures/holdout-forecasts.png)

**Rolling-origin cross-validation, 13 origins from February 2022 to February 2025.** RMSE of
12-step-ahead forecasts on the log scale. The periods are defined by the last training
observation: up to December 2022 (near the break), 2023 (early stable) and February 2024 to
February 2025 (stable).

| model | all origins | near_break (4) | early_stable (4) | stable (5) |
|---|---:|---:|---:|---:|
| ets | 0.088 | **0.0960** | 0.0842 | **0.0851** |
| arimax_d1 | 0.103 | 0.142 | 0.0807 | 0.0898 |
| sarima | 0.104 | 0.156 | **0.0729** | 0.0887 |
| arimax_level | 0.145 | 0.186 | 0.119 | 0.132 |

Paired t-tests across origins: ETS is numerically best but not statistically distinguishable from
`arimax_d1` (p = 0.24), `arimax_d1` and SARIMA are essentially tied (p = 0.74), and the level
model is significantly worse than SARIMA (p < 0.001). The rolling forecast errors overlap, so
these p-values are supportive and not conclusive.

**Final forecast, April 2026 to March 2027.** SARIMA and `arimax_d1` give nearly identical paths:
roughly 121,000 calls over the year, between about 9,600 and 10,700 a month. ETS gives
approximately 130,000.

![Calls since 2022 and the 12-month forecasts of the three retained models](figures/final-forecast.png)

## Reproduce

The notebook was rendered with R 4.6.0 and Quarto 1.9.

```r
install.packages(c("fpp3", "readr", "urca", "strucchange", "gets", "knitr", "rmarkdown"))
```

```sh
quarto render analysis.qmd
```

## Repository

```
paper.pdf       the paper
analysis.qmd    the code behind the paper
analysis.html   the rendered notebook
data/           the ISTAC file and its source
figures/        images from the notebook
```

## Limitations

- Only the telephone channel is counted. WhatsApp (from March 2021) and web chat (from September
  2022) are published separately, so the phone count is an increasingly partial measure of demand.
- The residuals show mild heteroskedasticity around the regime change. A model of the conditional
  variance, such as a GARCH-type error process, would likely give better-calibrated prediction
  intervals.
- No external covariates are used, such as media coverage or search volume, and the series is not
  broken down by who makes the call.

## Credits

The paper was written in spring 2026 by Giorgio Imbò, Valerio Gatti, Mattia Malipiero and Giada
Salvato for the Predictive Analytics course of the MSc in Business Administration and Data Science
at Copenhagen Business School.

Data source: Instituto Canario de Estadística (ISTAC).
