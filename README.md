# Workout Wednesday Challenges: Power BI and Sigma

My solutions to [Workout Wednesday](https://www.workout-wednesday.com/), a weekly challenge where you rebuild a report from a set of requirements. I use it to practise data modelling, DAX and report design.

**11 challenges completed so far:** 9 in Power BI and 2 in Sigma.

## Power BI

| Challenge | What I practised | Files |
|---|---|---|
| Week 1 | Data model: one fact table, two dimension tables | [Open](power-bi/week-01-data-model) |
| Week 2 | KPI report and a profit column in Power Query | [Open](power-bi/week-02-kpi-report) |
| Week 3 | Year slicer and visual interactions | [Open](power-bi/week-03-interactivity) |
| Week 4 | Drill-through from conference to school | [Open](power-bi/week-04-drill-through) |
| Week 6 | Long labels, matrix layout and cross-filtering | [Open](power-bi/week-06-long-labels) |
| Week 7 | Unpivoting data, conditional formatting with icons | [Open](power-bi/week-07-conditional-formatting) |
| Week 8 | Switching measures with DAX `SWITCH()` | [Open](power-bi/week-08-switch-measures) |
| Week 9 | Forecasting and anomaly detection | [Open](power-bi/week-09-forecast-anomalies) |
| Week 48 | Scatter plot split into four quadrants | [Open](power-bi/week-48-festive-scatter) |

## Sigma

| Challenge | What I practised | Files |
|---|---|---|
| Week 1 | Area chart by quarter | [Open](sigma/week-01-area-chart) |
| Week 2 | Bar chart that drills from region to state, city and store | [Open](sigma/week-02-drillable-bar-chart) |

## Highlights

### College sports finances (Weeks 1 to 4)

One report built up over four weeks: model, KPIs, interactions, then drill-through. In 2016 the Mid-American Conference lost about $8.3M, and Toledo had the biggest loss at about $5.4M.

![School View after drilling through to one conference](power-bi/week-04-drill-through/school-view.png)

### Great Lakes ice coverage (Weeks 7 and 9)

Lake Erie froze over completely most often (1978, 1979 and 1996), and no lake shows an upward trend from 1973 to 2020. The forecast for 2030 is about 55% average coverage, but its range is very wide.

![Forecast and anomaly charts](power-bi/week-09-forecast-anomalies/forecast-and-anomalies.png)

### One report, three measures (Week 8)

A slicer switches the whole page between revenue, expenses and profit, including the title and colours.

![Switching between measures](power-bi/week-08-switch-measures/report.gif)

### Festive treats (Week 48)

Each bubble is a treat, coloured by whether it is above or below the average cost and score.

![Scatter plot in four quadrants](power-bi/week-48-festive-scatter/report.png)

## Opening the reports

Download a `.pbix` file and open it in Power BI Desktop. The data is already inside. Refresh won't work, because the files point to folders on my laptop.

Challenge ideas and datasets come from the Workout Wednesday team. The builds here are mine.
