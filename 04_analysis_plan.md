# Analysis Plan

## Questions
1. Which areas of Karachi have the most recorded crimes?
2. At what times of day (hour, time period, day of week) do the most crimes occur?
3. Which fields are linked to each other (for example severity and weapon use)?
4. Can a simple model estimate whether a crime happens in the evening?
5. Where are the hotspots (area + time period)?

## Planned steps
1. Load the CSV with pandas and inspect shape, columns, and data types.
2. Check missing values and duplicates; clean and save `cleaned_karachi_crime.csv`.
3. Descriptive: counts by area, hour, time period, day of week, crime type, victim, and case status.
4. Diagnostic: day-by-hour heatmap, crimes vs FIR rate by area, hour box plot for the top 10 areas, correlation table.
5. Predictive: logistic regression for evening crime, with 25% of the data held out for testing.
6. Prescriptive: top area + time-period hotspots and an illustrative 20% reduction target for evening crimes in the top 6 areas.
7. Explain what each chart shows and what it cannot establish.

## Interpretation rules
- Say "reported crimes" every time; unreported crime is not in the data.
- Do not say why crime happens, or that an area or time causes crime.
- These are counts, not rates per resident, so do not call an area "more dangerous".
- The top areas are close in count (440 to 518 in the top 10); do not call one "much worse".
- The model performed close to chance (AUC 0.497), so describe patterns in past data only; do not use it to predict.
- The 20% target is illustrative, not a forecast.
- If a result looks surprising, check the underlying rows before interpreting it.