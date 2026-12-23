# India Air Quality, 2015 to July 2020

An Excel analysis of daily air quality readings from 26 Indian cities, published by the Central Pollution Control Board (CPCB). The workbook loads the raw files with Power Query, cleans them by documented rules, tests the data, and ends in an interactive dashboard with a six-year trend and a study of the 2020 lockdown. A one-page summary gives the findings and recommendations.

![Dashboard overview: cards, buttons, timeline and charts by city, month, year and AQI band](images/dashboard-overview.png)

## Deliverables

| File | What it is |
|---|---|
| [`AirQuality_Analysis.xlsx`](AirQuality_Analysis.xlsx) | Excel workbook, 26 cities, 1 January 2015 to 1 July 2020: Raw → Clean → Assumptions → Pivots → Tests → Dashboard → Insights |
| [`AirQuality_Summary.pdf`](AirQuality_Summary.pdf) | One-page summary: key findings and recommendations |
| [Google Sheets workbook](https://docs.google.com/spreadsheets/d/1Vvr7V-QV8UZ8Bd6ApF60Udtl1IM4nkATS5rsQO8M_Yg/edit?usp=sharing) | `AirQuality_2015_16`, view-only. It holds only the 2015–2016 data (10 cities): audit, pivots, charts, tests, a dashboard with slicers and insights |
| [`data/`](data) | The CPCB files: the full Excel set (2015 to July 2020) and the 2015–2016 Google Sheets set |
| [`PROJECT_GUIDE.md`](PROJECT_GUIDE.md) | The project brief: questions, cleaning steps, tests and expected numbers |
| [`TASKS.md`](TASKS.md) | Step-by-step task list, with the finished tasks ticked |
| [`DATA_PROFILE.md`](DATA_PROFILE.md) | Column-by-column profile of the data files |

## Key findings

- **Delhi, Patna, Gurugram and Lucknow have the worst air**, with an average AQI of 259, 241, 225 and 218. Aizawl is the cleanest at 35. Ahmedabad shows 452, but its CO readings average 22.2 against 1.2 in the other cities, so its AQI cannot be trusted and it is shown in orange.
- **Winter air is about twice as bad as monsoon air.** AQI climbs from October, peaks in November (242) and is lowest in July (112). Winter averages 221 and the monsoon 116.
- **PM2.5 fell 44% in the 2020 lockdown.** From 25 March to 31 May, against the same weeks of 2019, PM2.5 went from 53 to 30 µg/m³, NO2 fell 44% and AQI 43%. PM2.5 fell in all 19 cities measured in both years (paired t-test, p < 0.001). The weather differed too, so the lockdown may not explain all of it.
- **The trend needs care.** The all-city average fell from 212 in 2015 to 157 in 2019, partly because cleaner cities joined later: 7 cities had an AQI in 2015 and 26 in 2020. The six cities measured in every year fell 20%, not 26%.
- **Particles drive AQI.** PM10 (r = 0.90) and PM2.5 (r = 0.89) follow AQI most closely once Ahmedabad is left out.
- **Data coverage is 84%.** 24,850 of 29,531 city days have an AQI.

![Six-year trend for Delhi and all cities, and PM2.5 in each city during the lockdown weeks](images/lockdown.png)

## Recommendations

1. **Start winter plans in early October**, with Delhi, Patna, Gurugram and Lucknow first, so the measures are running before the November peak.
2. **Cut particles first:** road dust, construction dust and open burning.
3. **Fix the measurements:** check Ahmedabad's CO sensors before its AQI is ranked again, and raise data coverage to at least 90% of days in every city.

## Dashboard

Pick a year, season or city with the buttons, or a date range on the timeline. The cards and the four charts beside the buttons follow. The six-year trend and the lockdown section below always show all the data. Click the picture to see it at full size.

![Full dashboard](images/dashboard.png)

## How the pipeline works

```mermaid
flowchart LR
    A["data/Excel Dataset<br>CPCB CSV files"] --> B["Raw<br>Power Query loads<br>the city and<br>station files"]
    B --> C["Clean<br>typed columns, AQI capped<br>at 500, Ahmedabad CO flag,<br>Year, Month, Season"]
    S["Assumptions<br>cleaning rules<br>and settings"] --> C
    C --> D["Pivots<br>by city, month,<br>year and AQI band"]
    C --> E["Tests<br>19 data checks,<br>tests and the<br>guide's numbers"]
    D --> F["Dashboard<br>6 cards, buttons,<br>timeline, 6 charts"]
    E --> G["Insights<br>findings and<br>recommendations"]
    F --> H["AirQuality_Summary.pdf"]
    G --> H
```

| Sheet | What happens there |
|---|---|
| **Raw** | Power Query loads the CPCB files from `data/Excel Dataset`. |
| **Clean** | Typed columns plus the added ones: Year, Month, Season, AQI_clean (capped at 500), Is_Poor, Is_Severe, Has_AQI, Above_500 and the Ahmedabad CO_check. Pollutants with no reading stay blank, never 0. |
| **Assumptions** | The cleaning rules, the columns added in Clean, the limits of the data, and the settings in blue (AQI cap, lockdown dates, comparison dates, data folder) that the other sheets use. |
| **Pivots** | The pivot tables behind the dashboard. The first six follow the buttons and the timeline. |
| **Tests** | Did the files load completely, is the data clean, does every AQI match its band, what is missing, the six-year change, the lockdown against 2019, a paired t-test on the 19 cities, and the guide's numbers against this workbook. |
| **Dashboard** | The cards, buttons, timeline and charts shown above. |
| **Insights** | The findings and recommendations, with the numbers taken from the other sheets by formula. |

## Quality checks

- **Excel workbook:** all 19 data checks pass and all 29 numbers in the project guide match, as live formulas on the Tests sheet.
- **Google Sheets workbook (2015–2016 only):** matches all 45 check values in the guide. [Open it](https://docs.google.com/spreadsheets/d/1Vvr7V-QV8UZ8Bd6ApF60Udtl1IM4nkATS5rsQO8M_Yg/edit?usp=sharing) (view-only).

## The one-page summary

<a href="AirQuality_Summary.pdf"><img src="images/summary.png" alt="One-page summary with findings, recommendations and the dashboard"></a>

Click the page to open the PDF.

## How to open and use the workbook

1. Download `AirQuality_Analysis.xlsx` and the `data` folder, and keep them together, so the workbook finds `data/Excel Dataset/`.
2. Open the workbook in Excel 2019 or later on Windows. Every result is already calculated.
3. On the **Dashboard**, click the Year, Season and City buttons, or drag the timeline. Hold Ctrl to pick more than one button.
4. To reload the data, choose **Data → Refresh All**. Allow the data connection if Excel asks. The queries, pivots and charts all update.
5. To change the AQI cap, the lockdown weeks or the comparison years, edit the blue cells on the **Assumptions** sheet.

## Repository layout

```
.
├── AirQuality_Analysis.xlsx   Excel workbook
├── AirQuality_Summary.pdf     one-page summary
├── data/
│   ├── Excel Dataset/              full CPCB download, 2015 to July 2020
│   └── Google Sheets Datasheets/   2015–2016 set
├── images/                    screenshots used in this README
├── PROJECT_GUIDE.md           project brief
├── TASKS.md                   task list
├── DATA_PROFILE.md            column profile
└── LICENSE
```

## Data source

Central Pollution Control Board (CPCB) daily city and station readings, published on Kaggle as *Air Quality Data in India*, 1 January 2015 to 1 July 2020.

Analysis and workbook by KyRo7777.
