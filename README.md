
<h2 style="font-size:40px;">Cricket Performance Analysis (Power BI+ Web)</h2>

 Link: https://app.powerbi.com/view?r=eyJrIjoiMWFmNDJmZWItNzU2Yi00MzJmLWFjZTItMjhiZjAwNjQ4YWI4IiwidCI6IjIzODk2NDkwLTdlNzMtNGQ1Zi1hZjQ5LTBmMjUwMzQ5NWQ3NSJ9&pageName=64076f322671638269c2

 Overview

This Power BI dashboard provides an in-depth analysis of **cricket player performance** using real-world data sourced from **ESPN Sports web data**.
The report helps users understand player effectiveness across **Batting, Bowling, and Fielding** dimensions through interactive visuals and performance metrics.

The dashboard is designed to support:

* Performance comparison between players
* Identification of strengths and improvement areas
* Data-driven insights for cricket analysis enthusiasts, analysts, and selectors

The report consists of **three dedicated pages**, each focused on a core aspect of the game:

* **Batting**
* **Bowling**
* **Fielding**

---

Problem Statement

Cricket performance data is often scattered and difficult to interpret without proper visualization.
This project aims to transform raw cricket statistics into **clear, meaningful insights** by leveraging Power BI’s data modeling, DAX calculations, and interactive reporting capabilities.

Using this dashboard, users can:

* Analyze batting efficiency using strike rate and run metrics
* Evaluate bowling effectiveness through wickets, economy, and averages
* Review fielding contributions such as catches and run-outs
* Compare players dynamically using slicers and filters

---

Tools & Technologies Used

* **Power BI Desktop**
* **Web Data Source (ESPN Sports)**
* **Power Query Editor**
* **DAX (Data Analysis Expressions)**
* **CSV & Excel datasets**
* **Custom background images for enhanced UI**

---

Steps Followed

Data Preparation & Transformation

* **Step 1:** Data was imported into Power BI using **Web data source** from ESPN Cricket statistics.
* **Step 2:** Additional supporting datasets were loaded from CSV and Excel files.
* **Step 3:** Power Query Editor was used to:

  * Clean and format columns
  * Validate column distribution, quality, and profile
  * Handle missing or inconsistent values
* **Step 4:** Column profiling was enabled on the **entire dataset** to ensure data accuracy.

---

Report Design & Pages

* **Step 5:** The report was structured into **three separate pages**:

  * **Batting Analysis**
  * **Bowling Analysis**
  * **Fielding Analysis**
* **Step 6:** Each page uses a **custom background image** relevant to the theme:

  * Batsman image for Batting page
  * Bowler image for Bowling page
  * Fielder image for Fielding page
* **Step 7:** A consistent color theme and layout were applied for visual clarity and professional appearance.

---

 Measures & Calculations

* **Step 8:** Multiple **DAX measures** were created to calculate key cricket metrics such as:

  * Strike Rate
  
  Strike Rate = 
 DIVIDE(
    SUM(Batting[Runs]) * 100,
    SUM(Batting[Balls Faced])
)

  * Runs Scored

  Total Runs = 
SUM(Batting[Runs])

  * Wickets Taken

  Total Wickets = 
SUM(Bowling[Wickets])

  * Bowling Economy

  Bowling Economy = 
DIVIDE(
    SUM(Bowling[Runs Conceded]) * 6,
    SUM(Bowling[Overs Bowled])
)

  * Fielding Contributions

  Fielding Contributions = 
SUM(Fielding[Catches]) + SUM(Fielding[Run Outs])

* **Step 9:** Calculated fields were designed to enable dynamic filtering and player comparisons.
* **Step 10:** Measures automatically adjust based on slicer selections and page-level filters.

---

Interactivity & Filters

* **Step 11:** Slicers were added to allow filtering by:

  * Player Name
  * Match Type
  * Team
* **Step 12:** Visual-level and page-level filters ensure focused analysis per page.

---

### Publishing

* **Step 13:** After validation and testing, the report was published to **Power BI Service** for online access and sharing.

---

Key Insights

### Batting Insights

* Strike rate analysis highlights aggressive and consistent batsmen.
* Run distribution visuals help identify high-impact performers.
* Player comparisons reveal form and consistency trends.

### Bowling Insights

* Wicket-taking ability and economy rates identify effective bowlers.
* Performance trends vary across match formats.
* Helps distinguish attacking vs defensive bowlers.

### Fielding Insights

* Fielding metrics showcase overall contribution beyond batting and bowling.
* Highlights players with strong catching and ground fielding abilities.

---

Conclusion

This Cricket Performance Analysis Dashboard demonstrates how **real-time web data** can be transformed into **actionable sports insights** using Power BI.
The project showcases skills in:

* Data modeling
* DAX calculations
* UI/UX-focused dashboard design
* Sports analytics

