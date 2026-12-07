# Data Quality Log

## File inspected
`output_with_duplicates.csv`: 16,500 rows and 20 columns (raw). After cleaning: 14,000 rows, saved as `cleaned_karachi_crime.csv`. 

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | `df.shape` | 16,500 rows, 20 columns | Recorded |
| Missing values | `df.isna().sum()` | 0 in every column except `Item_Recovered` (6,132 missing) | See cleaning decisions |
| Duplicate records | `df.duplicated().sum()` | 2,500 exact duplicate rows | Removed |
| Duplicate IDs | `df["Case_ID"].nunique()` | 14,000 unique IDs in the raw file; matches the 14,000 rows left after removing duplicates | Accepted |
| Data types | `df.info()` | `Hour_24`, `Year`, `Suspects_Arrested` are integers; `Latitude`, `Longitude` are decimals; all others are text | `Date` converted to a real date |
| Date range | Min and max of `Date` | 1 Jan 2020 to 7 Jan 2021; 13,731 records in 2020 and 269 in January 2021 | Kept; 2021 records excluded from the monthly chart only |
| Hour values | `Hour_24` must be a whole number from 0 to 23 | [Result, e.g. "min 0, max 23"] | [Accepted] |
| Suspects arrested | Must be a whole number, not negative | [Result, e.g. "min 0, max X"] | [Accepted] |
| Coordinates | Latitude and longitude should fall in the Karachi area | [Result, e.g. "latitude between X and Y"] | [Accepted] |
| Category values | Check unique values in `Severity`, `Victim_Gender`, `Case_Status`, `Weapon_Used`, `FIR_Registered` for typos | [Result, e.g. "no spelling variants found"] | [Accepted] |
| Units | Confirm column meanings | Defined in the data dictionary | Recorded |

## Cleaning decisions
| Change | Reason | Rows affected |
|---|---|---|
| Removed exact duplicate rows with `drop_duplicates()` | The same record appeared more than once, which would double count crimes | 2,500 removed (16,500 to 14,000) |
| Filled blank `Item_Recovered` with "Not Registered" | The blanks are not errors; [the item field is empty when no FIR was registered] | 6,132 in the raw file [confirm count after duplicates removed] |
| Converted `Date` from text to a date using `dd-mm-yyyy` | Needed for date calculations | All rows |
| Added `Time_Period`, `Severity_Score`, `Weapon_Num`, `FIR_Num` | Needed for charts, the correlation table and the model | All rows |

No values were corrected or imputed. The CSV was not edited by hand; all changes were made in the notebook and saved to a new file.

## Remaining concerns
- The data is fictional, so its patterns reflect how the file was created and must not be used to estimate real crime in Karachi.
- Only about one year of records is included, and only 269 records fall in 2021.
- Counts are raw numbers and are not adjusted for the population of each area.
- The model for evening crime performed no better than chance (AUC about 0.50).