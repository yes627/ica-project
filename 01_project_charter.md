# Project Charter

## Team and project
- **Team ID:** Team Strix
- **Project title:** From Data to Decisions: Crime in Karachi
- **Team members:** [Ayesha Awan,Sharleez Afzaal,Salman jalal,Sufyan] (Coordinator):Sharleez Afzaal (Data inspection and quality log): salman jalal (Analysis Lead):salman jalal (Documentation & Presentation): ayesha awan
- **Course:** Introduction to Computer Applications (ICA)
- **Data source:** Karachi crime records (CSV file provided to our group), 16,500 rows and 20 columns before cleaning

## Problem and research question
Crime affects where people feel safe and when they travel, but a single year of reported records cannot show the full picture of crime in Karachi. Our question is:

> In this dataset, which areas of Karachi and what times of day experience the highest number of crimes?

## Objectives
1. Load and inspect the CSV with pandas.
2. Check data types, missing values, and duplicates, and record every cleaning decision (for example, removing 2,500 duplicate rows and handling blank Item_Recovered values).
3. Summarize crimes by area, hour, time period, day of week, and crime type.
4. Create clear, labeled charts (areas, hours, day-by-hour heatmap) and explain what they show.
5. Examine links between fields (diagnostic) and test a simple model for evening crimes (predictive).
6. 6. Identify the area and time-period hotspots (evening, 6pm to 11pm, in the six areas with the most crimes), and set a 20% reduction target for evening crimes there, clearly labeled as illustrative and not a forecast (prescriptive).