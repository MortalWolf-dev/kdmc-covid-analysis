
# COVID-19 in Kalyan-Dombivli (KDMC)
### August 2021 – July 2022

A Power BI dashboard exploring COVID-19 cases across Kalyan-Dombivli using cleaned daily case data.

## Dashboard Pages

- **Overview** – Key statistics, daily and monthly trends, and zone-wise case distribution.
- **Zone Comparison** – Zone totals, monthly heat map, stacked columns, and 7-day trends.
- **About Project** – Data source, methodology, findings, and limitations.

## Key Insights

- 27,153 total recorded cases during the selected period.
- The highest daily count was 1,592 cases on 9 January 2022.
- January 2022 accounted for approximately 69% of all recorded cases.
- Kalyan West had the largest share of recorded cases.

## Zone-wise Distribution

| Zone | Share |
|---|---:|
| Kalyan West | 36.9% |
| Dombivli East | 31.8% |
| Kalyan East | 16.4% |
| Dombivli West | 14.8% |

*Shares may not sum to 100% because of rounding.*

## Dashboard Screenshots

### Overview

![Overview](powerbi/Screenshots/overview.png)

January 2022 accounted for approximately 69% of all recorded cases.

### Zone Comparison

![Zone Comparison](powerbi/Screenshots/zone-comparison.png)

Kalyan West and Dombivli East together accounted for approximately 68.7% of recorded cases.

### About Project

![About Project](powerbi/Screenshots/about-project.png)

The project documents the data source, cleaning process, methodology, and limitations.

## How to Open

1. Download or clone this repository.
2. Install Power BI Desktop on Windows.
3. Open `powerbi/KDMC_COVID19_Dashboard.pbix` in Power BI Desktop.

Screenshots are available in `powerbi/Screenshots/` for visitors who do not have Power BI Desktop.

## Project Structure

```text
kdmc-covid-analysis/
├── README.md
├── data/
│   └── kdmc_covid_clean.csv
├── powerbi/
│   ├── KDMC_COVID19_Dashboard.pbix
│   └── Screenshots/
│       ├── overview.png
│       ├── zone-comparison.png
│       └── about-project.png
└── notebooks/
    └── KDMC_COVID19_Data_Cleaning.ipynb
```
## Data Source

Daily case figures were collected from the Smart City KDMC COVID-19 Tracker (KDMC COVID-19 Dashboard) and compiled into a single dataset. The four zones were taken directly from the original dashboard, with no ward-level grouping. This is an independently compiled dataset and is not an official KDMC publication.

## Limitations

- The dataset contains 327 recorded days out of the 365-day period, so monthly totals cover recorded days only.
- Figures are reported cases, not true infections, and depend on testing and reporting practices.
- The source dashboard may be archived, so the figures may not be independently verifiable today.

## Links

- [Kaggle dataset](https://www.kaggle.com/datasets/pkunalsr89/covid-numbers-of-kdmc)
- [Kaggle notebook](https://www.kaggle.com/code/pkunalsr89/cnkdmc)
- [LinkedIn](https://www.linkedin.com/in/kunal-pagare-32b718242)

## Author

**Kunal Balwant Pagare**

Information Technology Engineer | Data Analytics
