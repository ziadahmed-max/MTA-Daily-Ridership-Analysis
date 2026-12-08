# MTA Daily Ridership Analysis (March 2020 â€“ October 2024)

An end-to-end data analysis project analyzing New York Metropolitan Transportation Authority (MTA) daily ridership volumes and post-COVID recovery trends across **7 modes** (6 public transit modes + 1 traffic mode) from **March 2020 to October 2024** (56 months / 1,706 days) using **Python**, **Microsoft Excel**, and **Power BI**.

---

## Work Plan

1. **Data Understanding & Structure:** Inspected the daily ridership table (`MTA_Daily_Ridership`) and dimension tables (`Dim_Transportation` and `Dim_Date`) covering 7 MTA modes from March 2020 to October 2024.
2. **Data Cleaning & Preprocessing (Python):** Handled missing values, duplicates, and negative values, standardized text/columns, merged dimension tables, and checked outliers and distributions in `MTA_Data_Analysis.ipynb`.
3. **Exploratory Data Analysis (EDA):** Analyzed monthly and yearly trends, day-of-week patterns, weekday vs. weekend splits, and mode-level recovery rates.
4. **Excel Analysis & Dashboard:** Built analytical summary tables, KPIs, charts, a dashboard view, and key findings/recommendations in `MTA_Ridership_Analysis.xlsx`.
5. **Power BI Report:** Built a 4-page interactive report (`Introduction`, `Overview`, `Trends and recovery`, and `Mode Deep-Dive and Actions`) in `MTA_ProjectV3.pbix`.
6. **Repository & Documentation:** Organized project files, prepared dashboard screenshots, and documented the project in `README.md`.

---

## Roles & Responsibilities

| Member | Responsibilities |
| :--- | :--- |
| **Fatema Elzahraa Adel** | Data exploration, preprocessing support, and analytical validation |
| **Rodina Fathy** | Excel data organization, summary tables, and quality checks |
| **Marwa Essam** | Trend analysis, insights summary, and recommendations |
| **Mohamed Abdelfatah** | Power BI report design, visuals, and dashboard layout |
| **Mohamed Rafaat** | Data modeling, KPI verification, and cross-tool consistency |
| **Ziad Ahmed** | Python cleaning/EDA notebook, Excel dashboard, repo structure, and `README.md` |

---

## KPIs

* **Period & Scope:** March 2020 â€“ October 2024 (56 months / 1,706 days) across **7 modes** (Subways, Buses, Bridges and Tunnels, LIRR, Metro-North, Access-A-Ride, and Staten Island Railway).
* **Ridership Recovery:** Dropped to **~22.8M** monthly riders in **April 2020** (**11.4%** recovery) and reached **~197.7M** in **October 2024** (**86.4%** recovery).
* **Average Recovery Rate:** Weighted average recovery of **62.4%** (unweighted mode-day average of **62.5%**), hitting **86.4%** in October 2024.
* **Key Mode Highlights:** **Subways** lead volume (**4.28B** riders, **54.0%** share), followed by **Buses** (**1.72B**, **21.7%**) and **Bridges and Tunnels** (**~1.46B**, **18.4%** with **93.4%** average recovery); **Access-A-Ride** averages **86.2%** recovery.
* **Day-of-Week Pattern:** Wednesday has the highest average daily ridership (**~5.40M**), while weekend recovery (**66.2%**) exceeds weekday recovery (**61.1%**).

---

## Instructor

* **Instructor:** Kareem Bakli

---

## Project Files

* [Project-Files/Python/MTA_Data_Analysis.ipynb](Project-Files/Python/MTA_Data_Analysis.ipynb)
* [Project-Files/Excel/MTA_Ridership_Analysis.xlsx](Project-Files/Excel/MTA_Ridership_Analysis.xlsx)
* [Project-Files/Power-BI/MTA_ProjectV3.pbix](Project-Files/Power-BI/MTA_ProjectV3.pbix)
* [Project-Files/Dataset/Raw](Project-Files/Dataset/Raw)
* [Project-Files/Dataset/Processed](Project-Files/Dataset/Processed)
* [Screenshots](Screenshots)
