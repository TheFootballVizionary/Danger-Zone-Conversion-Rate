# Danger Zone Conversion Rate (DZCR)

## Project Overview

This project introduces Danger Zone Conversion Rate (DZCR),
a spatially contextualised metric developed to evaluate
finishing efficiency within a predefined geographical area
of the football pitch.

The framework is constructed using StatsBomb event-level
data and Python, with Harry Kane's 2015/16 Premier League
shooting data serving as an illustrative case study.

## Research Objective

The objective is to establish a spatial framework for
evaluating finishing efficiency, whilst accounting for
variations in underlying chance quality.

## Spatial Definition: The Danger Zone

The Danger Zone is defined as the rectangular area extending
from the goal line to the edge of the penalty area,
encompassing the full lateral width of the six-yard box.

The rationale behind this spatial definition is that central
shooting locations generally afford strikers favourable
shooting angles and a greater variety of shot placement
options.

Using the StatsBomb 120 x 80 coordinate system:

| Parameter | Boundary |
|-----------|----------|
| Minimum X | 102 |
| Maximum X | 120 |
| Minimum Y | 30 |
| Maximum Y | 50 |
| Length | 18 yards |
| Width | 20 yards |
| Nominal Area | 360 square yards |

![Danger Zone Spatial Framework](visualisations/DZCR_01_Danger_Zone_Spatial_Methodology.png)

## Metric Development

### Danger Zone Conversion Rate (DZCR)

The percentage of non-penalty shots originating within
the Danger Zone that are converted into goals.

$$
DZCR = \frac{G_{DZ}}{S_{DZ}} \times 100
$$

### Expected Danger Zone Conversion Rate (xDZCR)

The expected percentage of Danger Zone attempts converted
into goals, based on their cumulative expected goals.

$$
xDZCR = \frac{xG_{DZ}}{S_{DZ}} \times 100
$$

### Danger Zone Conversion Overperformance (DZCO)

The percentage-point differential between observed and
expected Danger Zone conversion rates.

$$
DZCO = DZCR - xDZCR
$$

Where:

- G = Goals scored
- S = Shot attempts
- xG = Expected goals
- DZ = Danger Zone

## Methodology

1. Competition selection and raw event data extraction.
2. Non-penalty shot event filtration.
3. Spatial coordinate extraction and data validation.
4. Danger Zone shot identification.
5. Striker identification and eligibility filtering.
6. Player-level statistical aggregation.
7. Danger Zone conversion metric calculation.
8. xG overperformance and exploratory correlation analysis.
9. Spatial and statistical visualisation.

All penalties and penalty shootout attempts are excluded.

## Practical Application: Harry Kane

### Premier League 2015/16 | Tottenham Hotspur

Harry Kane's non-penalty shooting data is used to
illustrate the practical application of the Danger Zone
Conversion Rate framework.

The visualisation incorporates:

- Spatial distribution of Danger Zone shot attempts.
- Successful and unsuccessful shooting outcomes.
- Shot marker sizes scaled according to expected goals.
- Observed and expected Danger Zone conversion rates.
- Conversion overperformance relative to chance quality.

![Harry Kane Danger Zone Shot Map](visualisations/Harry_Kane_Danger_Zone_Conversion_Rate_PL_2015_16.png)

## Methodological Limitations

Danger Zone Conversion Rate measures observed finishing
efficiency within a spatially restricted area, rather
than isolated finishing ability.

Individual opportunities remain subject to differences
in defensive pressure, goalkeeper positioning, shot
technique and underlying chance quality.

Expected conversion rates and conversion overperformance
provide complementary context when interpreting DZCR.

## Future Research

Future iterations of this project will investigate:

- The relationship between DZCR and non-penalty goals per 90.
- The relationship between DZCR and xG overperformance.
- Finishing consistency inside and outside the Danger Zone.
- Cross-season stability of Danger Zone conversion rates.
- Applications within striker recruitment and identification.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- mplsoccer
- statsbombpy
- SciPy
- Statsmodels
- adjustText

## Data Source

[StatsBomb Open Data](https://github.com/statsbomb/open-data)

Competition: English Premier League

Season: 2015/2016

## Author

Hasan Ali Ahmad

Football Vizionary

Analysis, Metric Development & Visualisation
