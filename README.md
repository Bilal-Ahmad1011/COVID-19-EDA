# COVID-19 Exploratory Data Analysis

## Project Overview

This project explores reported COVID-19 cases, deaths, and vaccinations using the Our World in Data (OWID) dataset. The notebook inspects and prepares the data, summarizes key patterns, and presents them with visualizations.

## Project Objectives

- Inspect the dataset structure, date coverage, and missing values.
- Explore global cumulative COVID-19 case trends.
- Compare the latest available cumulative case counts for the top five countries.
- Examine relationships between cases, deaths, and vaccinations.
- Visualize the relationship between each country's latest reported cases and deaths.

## Dataset

The project uses the Our World in Data COVID-19 dataset:

- [OWID COVID-19 dataset source](https://github.com/owid/covid-19-data/tree/master/public/data)
- [Download the CSV](https://covid.ourworldindata.org/data/owid-covid-data.csv)

The local file is `data/owid-covid-data.csv`. The analysis loads these five columns: `location`, `date`, `total_cases`, `total_deaths`, and `total_vaccinations`. The included dataset covers **2020-01-01 to 2024-08-14**.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
COVID-19-EDA/
├── data/
│   └── owid-covid-data.csv
├── notebooks/
│   └── covid19_eda.ipynb
├── outputs/
│   ├── covid19_cases_vs_deaths.png
│   ├── covid19_correlation_heatmap.png
│   ├── global_covid_cases_trend.png
│   └── top_5_countries_cases.png
├── .gitignore
├── README.md
└── requirements.txt
```

## Data Analysis and Visualizations

### Global COVID-19 Cases Trend Over Time

The line chart shows reported global cumulative cases over time.

![Global COVID-19 cases trend](outputs/global_covid_cases_trend.png)

### Top 5 Countries by Total COVID-19 Cases

The bar chart compares each country's latest available cumulative case count.

![Top five countries by COVID-19 cases](outputs/top_5_countries_cases.png)

### COVID-19 Metrics Correlation Heatmap

The heatmap summarizes correlations among cases, deaths, and vaccinations using rows with complete values for all three metrics.

![COVID-19 metrics correlation heatmap](outputs/covid19_correlation_heatmap.png)

### COVID-19 Cases vs Deaths by Country

The scatter plot compares the latest available reported cases and deaths for each included country.

![COVID-19 cases vs deaths scatter plot](outputs/covid19_cases_vs_deaths.png)

## Key Findings

- The dataset contains **255 unique locations** and covers **2020-01-01 to 2024-08-14**.
- The latest available World record is dated **2024-08-04**, with approximately **775.87 million cumulative cases**.
- The top five countries by latest available cumulative cases are:

  | Country | Total cases |
  | --- | ---: |
  | United States | 103.44 million |
  | China | 99.37 million |
  | India | 45.04 million |
  | France | 39.00 million |
  | Germany | 38.44 million |

- The calculated correlations are:
  - Cases vs. deaths: **0.96**
  - Cases vs. vaccinations: **0.91**
  - Deaths vs. vaccinations: **0.87**

## How to Run the Project

1. Clone the repository using its Git URL:

   ```bash
   git clone <repository-url>
   cd COVID-19-EDA
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   On Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the project dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch the notebook from the `notebooks` directory so its relative data and output paths resolve:

   ```bash
   cd notebooks
   jupyter notebook covid19_eda.ipynb
   ```

## Important Note

Correlation describes an association in the observed data; it does not prove causation. Missing values are excluded from the correlation calculation and may affect the results and their interpretation. Reported counts and coverage may also vary across locations and dates.

## Conclusion

This project demonstrates a beginner-friendly workflow for inspecting, preparing, and exploring global COVID-19 data. Its charts summarize the case trend, country comparisons, and relationships among reported metrics while highlighting important limits in interpreting the data.