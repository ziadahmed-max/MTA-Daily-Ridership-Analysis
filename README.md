# 🚇 MTA Daily Ridership Analysis (March 2020 – October 2024)

## 📌 Project Overview (English)
An end-to-end data analysis project analyzing New York Metropolitan Transportation Authority (**MTA**) daily ridership volumes and post-COVID recovery trends across **7 modes** (6 public transit modes + 1 traffic mode) from **March 2020 to October 2024** (56 months / 1,706 days) using **Python**, **Microsoft Excel**, and **Power BI**.

## 📌 فكرة المشروع (بالعربية)
مشروع متكامل لتحليل بيانات الركاب اليومية لهيئة النقل الحضري في نيويورك (**MTA**) واتجاهات التعافي بعد جائحة كورونا عبر **7 وسائل/مسارات نقل** (6 وسائل نقل عام + وسيلة مرور واحدة) خلال الفترة من **مارس 2020 حتى أكتوبر 2024** (56 شهراً / 1,706 يوم) باستخدام **Python** و**Microsoft Excel** و**Power BI**، بهدف فهم أنماط الحركة، ومقارنة أيام العمل بعطلات نهاية الأسبوع، واستخراج مؤشرات الأداء والتوصيات العملية.

---

## 🗺️ Work Plan

| Phase | Stage | Tool / Deliverable | Key Tasks Completed |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **Data Understanding & Structure** | Schema & Tables | Inspected `MTA_Daily_Ridership`, `Dim_Transportation`, and `Dim_Date` across 7 MTA modes (March 2020 – October 2024). |
| **Phase 2** | **Data Cleaning & Preprocessing** | `MTA_Data_Analysis.ipynb` *(Python)* | Handled missing values, duplicates, and negative values, standardized text/columns, merged dimension tables, and checked outliers. |
| **Phase 3** | **Exploratory Data Analysis (EDA)** | `MTA_Data_Analysis.ipynb` *(Python)* | Analyzed monthly and yearly trends, day-of-week patterns, weekday vs. weekend splits, and mode-level recovery rates. |
| **Phase 4** | **Excel Analysis & Dashboard** | `MTA_Ridership_Analysis.xlsx` *(Excel)* | Built analytical summary tables, KPIs, charts, a dashboard view, and key findings/recommendations. |
| **Phase 5** | **Power BI Interactive Report** | `MTA_ProjectV3.pbix` *(Power BI)* | Built a 4-page interactive report (`Introduction`, `Overview`, `Trends and recovery`, and `Mode Deep-Dive and Actions`). |
| **Phase 6** | **Repository & Documentation** | GitHub Repo & `README.md` | Organized project files, prepared dashboard screenshots, and documented the full workflow and deliverables. |
---

## 👥 Roles & Responsibilities

| Member | Role | Key Responsibilities |
| :--- | :--- | :--- |
| **Fatema Elzahraa Adel** | **Power BI Data Visualization & Storytelling** | Designed the Power BI report pages, DAX measures, visual hierarchy, and cross-page navigation in `MTA_ProjectV3.pbix`. |
| **Ziad Ahmed** | **Power BI Reporting & GitHub Management** | Developed the interactive Power BI report (`MTA_ProjectV3.pbix`), structured the GitHub repository, and authored `README.md`. |
| **Mohamed Rafaat** | **Python Data Cleaning & Preprocessing** | Handled missing values, duplicates, and data validation, merged dimension tables, and prepared clean datasets in `MTA_Data_Analysis.ipynb`. |
| **Mohamed Abdelfatah** | **Python Exploratory Data Analysis (EDA)** | Analyzed ridership distributions, monthly/yearly trends, recovery patterns, and statistical summaries in `MTA_Data_Analysis.ipynb`. |
| **Rodina Fathy** | **Excel Data Modeling & Analysis** | Structured the analytical tables, built dynamic KPI formulas, and verified mode-level and weekday/weekend calculations in `MTA_Ridership_Analysis.xlsx`. |
| **Marwa Essam** | **Excel Dashboard & Business Insights** | Designed the Excel visual charts and dashboard layout, synthesized key findings, and drafted actionable recommendations in `MTA_Ridership_Analysis.xlsx`. |
---

## 🎯 KPIs

### 📊 Overall Performance & Recovery Summary

| Metric | Value | Key Takeaway |
| :--- | :--- | :--- |
| **📅 Analysis Period** | **March 2020 – October 2024** | **56 months** (1,706 days) across **7 transportation modes** |
| **📉 Lowest Monthly Ridership** | **~22.8M riders** *(April 2020)* | Dropped to **11.4%** recovery during peak COVID-19 restrictions |
| **📈 Peak Post-COVID Ridership** | **~197.7M riders** *(October 2024)* | Reached **86.4%** recovery by the end of the analysis period |
| **🔄 Overall Average Recovery** | **62.4%** *(weighted)* | **62.5%** unweighted mode-day average across the full timeline |
| **🗓️ Peak Day & Weekend Split** | **Wednesday (~5.40M/day)** | Weekend recovery (**66.2%**) outperforms weekday recovery (**61.1%**) |

### 🚆 Top Modes Breakdown

| Mode | Total Ridership | Volume Share | Average Recovery |
| :--- | :--- | :--- | :--- |
| **Subways** | **4.28B** | **54.0%** | Leading transit volume |
| **Buses** | **1.72B** | **21.7%** | Second-highest transit volume |
| **Bridges and Tunnels** | **~1.46B** | **18.4%** | **93.4%** *(highest recovery)* |
| **Access-A-Ride** | — | — | **86.2%** *(strong paratransit recovery)* |---

## 👨‍🏫 Instructor

* **Instructor:** Kareem Bakli
---

## 🖼️ Dashboard Preview

### 📊 Excel Dashboard
![Excel Dashboard](Screenshots/excel_dashboard.png)

### 📈 Power BI Report
![Power BI Overview](Screenshots/powerbi_overview.png)
![Power BI Trends and Recovery](Screenshots/powerbi_trends_recovery.png)

---

## 📂 Project Files

* **🐍 Python Notebook:** [Project-Files/Python/MTA_Data_Analysis.ipynb](Project-Files/Python/MTA_Data_Analysis.ipynb)
* **📊 Excel Workbook:** [Project-Files/Excel/MTA_Ridership_Analysis.xlsx](Project-Files/Excel/MTA_Ridership_Analysis.xlsx)
* **📈 Power BI Report:** [Project-Files/Power-BI/MTA_ProjectV3.pbix](Project-Files/Power-BI/MTA_ProjectV3.pbix)
* **🗄️ Raw Dataset Folder:** [Project-Files/Dataset/Raw](Project-Files/Dataset/Raw)
* **🧾 Processed Dataset Folder:** [Project-Files/Dataset/Processed](Project-Files/Dataset/Processed)
* **🖼️ Screenshots Folder:** [Screenshots](Screenshots)