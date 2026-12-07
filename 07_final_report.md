# Final Report: From Data to Decisions: Crime in Karachi

**Team:** Team Strix
**Dataset:** Karachi crime records (CSV provided to our group), 1 Jan 2020 to 7 Jan 2021
**Status:** Real data on reported crimes; results describe this dataset only.

## Executive summary
We analyzed 14,000 unique reported crime records from 35 areas of Karachi. Evening (6pm to 11pm) has the most crimes, 46.1% of the total, with a peak at 8pm. The six areas with the most crimes are Sachal, Gulshan-e-Maymar, Surjani Town, Site Superhighway, Korangi, and Mochko, but they are very close to each other and to the rest of the top 10. These results describe reported crimes in this dataset only.

## Research question
In this dataset, which areas of Karachi and what times of day experience the highest number of crimes?

## Data and method
The file had 16,500 rows and 20 columns. We removed 2,500 duplicate rows, converted dates, and filled blank Item_Recovered values with "Not Registered". We then used descriptive, diagnostic, predictive, and prescriptive analysis in Python.

## Findings
- **Areas:** Sachal (518), Gulshan-e-Maymar (515), Surjani Town (514), Site Superhighway (506), Korangi (504), and Mochko (497) recorded the most crimes. The 10th area in the top 10 recorded 440, so the gaps are small.
- **Time:** Crimes rise sharply from 6pm and peak at 8pm (1,267 records). Evening has 46.1%, Afternoon 21.1%, Night 17.7%, Morning 15.1%.
- **Day of week:** Saturday has the most crimes, but the differences between days are modest.
- **Crime types:** Motorbike Snatching (24.5%), Motorbike Theft (18.9%), and Mobile Phone Snatching (17.6%) are the most common.
- **Links between fields:** Severity and weapon use are moderately linked (correlation 0.54); suspects arrested and FIR registration are linked (0.39). Hour of day is not linked to the other fields.
- **Model:** Our model for predicting evening crimes had accuracy 0.529 and AUC 0.497, which is close to chance, so it does not predict evening crime reliably.
- **Hotspots:** [add your top hotspot from the `hot` table after running the cell].

## Interpretation
The strongest result is the time-of-day pattern: crimes cluster in the evening in all top areas. The area ranking is weaker, because counts are close and we have no population data to turn counts into rates. The data cannot explain why crimes occur when and where they do.

## Recommendation (illustrative)
Any extra effort could focus on evening hours in the six areas above. We set an illustrative target of reducing evening crimes there by 20%. This is not a forecast and does not mean the reduction is achievable.

## Limitations
1. Only reported crimes are included.
2. About one year of data; 2021 has only 7 days.
3. Counts, not rates per resident.
4. The model performs close to chance.
5. The analysis is descriptive and cannot establish causation.
6. [Data source and collection date not provided with the file.]

## Conclusion
Reported crimes in this dataset are concentrated in the evening, peaking at 8pm, while crime counts across the top areas are similar. A stronger study would add population data, more years, and a documented source.

## Team contribution statement
- sharleez afzaal: coordination and final review
- salman jalal: data inspection and quality log
- salman jalal: analysis and charts
- ayesha awan: documentation and presentation

All members reviewed the final report and can explain the analysis.