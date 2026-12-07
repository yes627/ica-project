# Presentation Plan (5 minutes)

## Slide 1 — Question and scope
**Headline:** Which areas of Karachi and what times of day have the most crimes?
Say that the data covers reported crimes from about one year.

## Slide 2 — Data and cleaning
14,000 unique records after removing 2,500 duplicates; 35 areas; 1 Jan 2020 to 7 Jan 2021.

## Slide 3 — When: time of day
Show the crimes-by-hour chart: peak at 8pm, evening = 46.1%. This is the strongest finding.

## Slide 4 — Where: areas
Show the top 10 areas chart. Say the top six are very close (497 to 518).

## Slide 5 — Heatmap and model
Day-by-hour heatmap (Saturday evening is the darkest). The model performs close to chance, so we use it only to show the limits of prediction.

## Slide 6 — Recommendation and limits
Illustrative 20% target for evening crimes in the top 6 areas (not a forecast). Limits: reported crimes only, one year, counts not rates, no causal claims.

## Likely questions
**Q: Is Sachal the most dangerous area?**
A: It has the most recorded crimes, but the top areas are close and we have counts, not rates per resident.

**Q: Why do crimes peak in the evening?**
A: Our data cannot tell us why. It only shows the pattern.

**Q: Can your model predict crime?**
A: No. Its AUC is 0.497, which is close to chance.

**Q: Where did the data come from?**
A: https://www.pbs.gov.pk/social-statistics-2/