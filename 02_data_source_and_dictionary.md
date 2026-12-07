# Data Source and Data Dictionary

## Dataset provenance
- **File:** `output_with_duplicates.csv` (raw); `cleaned_karachi_crime.csv` (saved after cleaning)
- **Creator:** Created by our group for this ICA course project
- **How it was created:** generated with a Python script using random values
- **Creation date:** 06-12-26
- **Coverage period of the records:** 1 January 2020 to 7 January 2021 (13,731 records in 2020; 269 records from 1–7 January 2021)
- **Source URL:** https://www.pbs.gov.pk/social-statistics-2/
- **License/permission:** Original work by our group for classroom use; no external license

## Size and cleaning summary
| Stage | Rows | Columns |
|---|---|---|
| Raw file | 16,500 | 20 |
| After removing 2,500 exact duplicate rows | 14,000 (unique Case IDs) | 20 |
| After adding derived fields | 14,000 | 24 |

The raw file contains 2,500 duplicate rows [included on purpose so that duplicate removal could be practised].

Cleaning steps: removed exact duplicates; filled blank `Item_Recovered` with "Not Registered"; converted `Date` to a real date (format `dd-mm-yyyy`).

## Data dictionary (original fields)
| Field | Meaning | Type | Unit / allowed values |
|---|---|---|---|
| `Case_ID` | Fictional unique case identifier | Text | Format `KHI-YYYY-######`, e.g. KHI-2020-103208 |
| `Area` | Karachi area label for the record | Text | 35 areas, e.g. Sachal, Korangi, SITE, Lyari |
| `Police_Station` | Police station label for the record | Text | Station name |
| `Date` | Date of the crime | Date | `dd-mm-yyyy` (text in raw file; converted after cleaning) |
| `Time` | Time of the crime | Text | 12-hour clock, e.g. 04:17 PM |
| `Hour_24` | Hour of the crime on a 24-hour clock | Integer | 0–23 |
| `Day_of_Week` | Day the crime occurred | Text | Monday–Sunday |
| `Month` | Month the crime occurred | Text | January–December |
| `Year` | Year the crime occurred | Integer | 2020, 2021 |
| `Crime_Type` | Category of crime | Text | 14 types: Motorbike Snatching, Motorbike Theft, Mobile Phone Snatching, Street Robbery, Cash Snatching, House Burglary, Pickpocketing, Shop Theft, Armed Assault, Car Theft, Extortion, Car Snatching, Murder, Kidnapping for Ransom |
| `Severity` | Seriousness of the crime | Text | Low, Medium, High, Critical |
| `Weapon_Used` | Whether a weapon was used | Text | Yes / No |
| `Victim_Gender` | Gender of the fictional victim | Text | Male, Female |
| `Victim_Age_Group` | Age band of the fictional victim | Text | Under 18, 18-25, 26-35, 36-45, 46-60, 60+ |
| `FIR_Registered` | Whether a First Information Report was registered | Text | Yes / No |
| `Case_Status` | Status of the case | Text | Not Registered, Unsolved, Recovered, Under Investigation, Closed |
| `Item_Recovered` | Whether stolen property was recovered | Text | Blank in 6,132 raw rows (no FIR registered); filled with "Not Registered" during cleaning. Other values: [list from the file] |
| `Suspects_Arrested` | Number of suspects arrested | Integer | Count |
| `Latitude` | Latitude of the location | Decimal | Degrees |
| `Longitude` | Longitude of the location | Decimal | Degrees |

## Derived fields (created in our notebook)
| Field | How it is made | Values |
|---|---|---|
| `Time_Period` | Grouped from `Hour_24` into 6-hour blocks | Night (12am-5am), Morning (6am-11am), Afternoon (12pm-5pm), Evening (6pm-11pm) |
| `Severity_Score` | `Severity` converted to a number for the correlation table | Low = 1, Medium = 2, High = 3, Critical = 4 |
| `Weapon_Num` | `Weapon_Used` as a number | Yes = 1, No = 0 |
| `FIR_Num` | `FIR_Registered` as a number | Yes = 1, No = 0 |

## Known limitations
- The data is fictional, so patterns in it (busiest area, busiest hour, model results) reflect how the file was created, not real crime.
- Only about one year of records (2020), so no long-term trends can be shown.
- The 269 records from January 2021 are kept for area and time-of-day results but excluded from the monthly chart so January is not counted twice.
- Counts are raw numbers, not rates per population.
- The predictive model (evening vs other times) performed no better than chance (AUC ≈ 0.50), so it should not be used to forecast crime.

## Data handling
No real personal information is included. Case IDs, victim details, areas and coordinates are invented. The values are suitable only for practising data cleaning and descriptive, diagnostic, predictive and prescriptive analysis.