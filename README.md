# Airline_delay_analysis
Exploratory Data Analysis (EDA) of U.S. airline arrival delays, cancellations, and root causes (2021–2023) using Python, pandas, matplotlib, and seaborn.



# Airline Delay Analysis

Exploratory Data Analysis (EDA), root-cause attribution, and operational performance review of commercial airline arrival delays, cancellations, and diversions using Bureau of Transportation Statistics (BTS) flight delay data (`Airline_Delay_Cause.csv`).

## 📌 Overview

This repository contains a Python exploratory data analysis notebook and a summary report examining airline operational performance across carriers and U.S. airports. The provided CSV spans **2013–2023** (`171,666` rows × `21` columns), while the summary report and saved notebook outputs document the **2021–2023** evaluation (`44,016` raw rows; `43,974` cleaned rows across `21` base columns).

## 📂 Repository Contents

* `Airline_Delay_Analysis.ipynb` — Jupyter notebook containing the end-to-end Python workflow: data exploration, cleaning, feature engineering, airline/airport/time/delay-cause breakdowns, statistical summaries, IQR outlier detection, correlation analysis, and visualizations.
* `Airline Delay Analysis Report.pdf` — Six-page report summarizing the 2021–2023 findings across data preprocessing, carrier reliability, hub congestion, delay causes, seasonal trends, and operational recommendations.
* `Airline_Delay_Cause.csv` — BTS flight delay dataset (`171,666` rows × `21` columns covering `2013–2023`).

## 🛠️ Tech Stack

* **Language:** Python
* **Data Analysis:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebook / Google Colab

## 🔍 Key Highlights (From the Notebook & 2021–2023 Report)

* **Data Preprocessing & Feature Engineering:** Inspected missing values, duplicates, zero counts, and negative values; removed incomplete records (including a malformed trailing row with `year = 20`); converted integer count/minute columns; created `date` and `month_name` fields; and engineered `delay_percentage`, `cancellation_percentage`, and `diversion_percentage`.
* **Delay Cause Attribution:** In the 2021–2023 report (`228,895,253` total arrival delay minutes across `43,974` cleaned records), **Late Aircraft Delay** (`36.85%`) and **Carrier Delay** (`35.42%`) account for `72.27%` of total arrival delay minutes, ahead of **NAS Delay** (`22.64%`), **Weather Delay** (`4.84%`), and **Security Delay** (`0.25%`).
* **Carriers & Hubs:** Total delay volume scales strongly with flight operations—led by high-volume carriers such as Southwest Airlines and major hubs such as DFW, ATL, and DEN—while rate-based metrics (`delay_percentage` and `cancellation_percentage`) highlight differences in relative reliability across carriers and airports.
* **Seasonality & Yearly Trends:** Delays peak during summer travel months (June–August, led by July) and dip in early autumn (September–November), with the 2021–2023 report highlighting a sharp surge in delay minutes and cancellations in `2022`.
* **Statistical & Correlation Findings:** Delay metrics are strongly right-skewed with heavy-tail hub outliers (`arr_delay` reaching `438,783` minutes in a single monthly station record), and arrival flight volume correlates strongly with delayed flight counts (`r = 0.936` in the notebook's correlation check).

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
