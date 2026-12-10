# Netflix Content Analysis Dashboard (Excel & Tableau)

![Netflix Content Analysis Dashboard](Dashboard-netflix%20Analysis.png)

## Project Overview
An end-to-end data analytics project exploring Netflix's global catalog of **5,839 titles** (as of November 2019). The dataset was cleaned and structured in Microsoft Excel, then visualized in **Tableau Desktop** as a dark-themed interactive dashboard featuring title-level lookup controls, geographic distribution, content type splits, genre rankings, rating breakdowns, and year-over-year catalog growth.

## Key Insights
* **Content Mix:** Movies dominate the catalog at **67.47% (3,937 titles)** compared to TV Shows at **32.53% (1,898 titles)**.
* **Top Genres:** **Dramas (995)**, **Comedies (730)**, and **Documentaries (634)** lead overall volume, followed closely by International TV Shows (546) and Action & Adventure (532).
* **Geographic Concentration:** The **United States (2,140)** and **India (726)** are the top two content-producing countries, followed by the United Kingdom (456).
* **Target Audience Ratings:** Mature and teen-oriented ratings—specifically **TV-MA (1,937)** and **TV-14 (1,593)**—account for the majority of the library.
* **Catalog Growth:** Content additions accelerated sharply starting in **2016**, driven primarily by rapid expansion in movie acquisitions.

## Workflow & Tools
* **Data Cleaning (Microsoft Excel):** Handled missing values, standardized date formats, and engineered helper columns (`Primary_Country`, `Primary_Genre`, `Year_Added`, `Duration_Value`) for clean aggregation.
* **Visualization & Interactivity (Tableau Desktop):** Built a multi-chart dashboard with an interactive Title/Type metadata lookup header, geographic map, packed bubble breakdown, ranked bar charts, and area growth trends with cross-filtering enabled.

## Repository Contents
* `Dashboard-netflix Analysis.png` — Exported high-resolution dashboard snapshot
* `Netflix Dashboard.twb` — Tableau workbook file
* `netflix_titles_nov_2019.csv` — Netflix catalog dataset used for analysis
