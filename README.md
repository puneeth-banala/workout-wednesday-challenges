# Workout Wednesday Challenges: Power BI and Sigma

My solutions to [Workout Wednesday](https://www.workout-wednesday.com/), a weekly challenge where you rebuild a report from a set of requirements. I use it to practise data modelling, DAX and report design.

**11 challenges so far:** 9 in Power BI, 2 in Sigma.

| Challenge | What I practised | Files |
|---|---|---|
| [2021 Week 1](https://www.workout-wednesday.com/pbi-2021-w01/) | Data model: one fact table, two dimension tables | [Open](power-bi/2021-week-01-data-model) |
| [2021 Week 2](https://www.workout-wednesday.com/pbi-2021-w02/) | KPI report and a profit column in Power Query | [Open](power-bi/2021-week-02-kpi-report) |
| [2021 Week 3](https://www.workout-wednesday.com/pbi-2021-w03/) | Year slicer and visual interactions | [Open](power-bi/2021-week-03-interactivity) |
| [2021 Week 4](https://www.workout-wednesday.com/pbi-2021-w04/) | Drill-through from conference to school | [Open](power-bi/2021-week-04-drill-through) |
| [2021 Week 6](https://www.workout-wednesday.com/pbi-2021-w06/) | Long labels, matrix layout and cross-filtering | [Open](power-bi/2021-week-06-long-labels) |
| [2021 Week 7](https://www.workout-wednesday.com/pbi-2021-w07/) | Unpivoting data, conditional formatting with icons | [Open](power-bi/2021-week-07-conditional-formatting) |
| [2021 Week 8](https://www.workout-wednesday.com/pbi-2021-w08/) | Switching measures with DAX `SWITCH()` | [Open](power-bi/2021-week-08-switch-measures) |
| [2021 Week 9](https://www.workout-wednesday.com/pbi-2021-w09/) | Forecasting and anomaly detection | [Open](power-bi/2021-week-09-forecast-anomalies) |
| [2026 Week 48](https://www.workout-wednesday.com/pbi-2026-w48/) | Scatter plot split into four quadrants | [Open](power-bi/2026-week-48-festive-scatter) |
| [2024 Week 1, Sigma](https://workout-wednesday.com/2024-week-1-sigma-can-you-recreate-this-area-chart/) | Area chart by quarter | [Open](sigma/2024-week-01-area-chart) |
| 2024 Week 2, Sigma | Bar chart that drills from region to state, city and store | [Open](sigma/2024-week-02-drillable-bar-chart) |

## Highlights

### College sports finances (2021 Weeks 1 to 4)

One report built up over four weeks: model, KPIs, interactions, then drill-through. In 2016 the Mid-American Conference lost about $8.3M, and Toledo had the biggest loss at about $5.4M.

![School View after drilling through to one conference](power-bi/2021-week-04-drill-through/school-view.png)

### Great Lakes ice coverage (2021 Weeks 7 and 9)

Lake Erie froze over completely most often (1978, 1979 and 1996), and no lake shows an upward trend from 1973 to 2020. The forecast for 2030 is about 55% average coverage, but its range is very wide.

![Forecast and anomaly charts](power-bi/2021-week-09-forecast-anomalies/forecast-and-anomalies.png)

### One report, three measures (2021 Week 8)

A slicer switches the whole page between revenue, expenses and profit, including the title and colours.

![Switching between measures](power-bi/2021-week-08-switch-measures/report.gif)

### Festive treats (2026 Week 48)

Each bubble is a treat, coloured by whether it is above or below the average cost and score.

![Scatter plot in four quadrants](power-bi/2026-week-48-festive-scatter/report.png)

## Opening the reports

Download a `.pbix` file and open it in Power BI Desktop. The data is already inside. Refresh won't work, because the files point to folders on my laptop.

Challenge ideas and datasets come from the Workout Wednesday team. The builds here are mine.
