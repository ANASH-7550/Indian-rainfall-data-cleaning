# Indian Rainfall Data Cleaning

Week 1 task for the Yuva Intern Data Analytics internship: find a dataset and clean it for analysis.

## Dataset
- Name: Rainfall in India (sub-division wise monthly rainfall, 1901-2015)
- Source: Kaggle (rajanand/rainfall-in-india), originally from the India Meteorological Department
- Size: 4,116 rows x 19 columns before cleaning, 4,108 rows x 19 columns after cleaning
- Columns: SUBDIVISION, YEAR, JAN to DEC, ANNUAL, JAN-FEB, MAR-MAY, JUN-SEP, OCT-DEC (rainfall in mm)

## Cleaning done
1. Checked for duplicate rows: none found.
2. Found 134 blank cells in 26 rows. Removed 8 rows with 3 or more missing months and filled 20 missing monthly values with the sub-division's average for that month. Recalculated ANNUAL and seasonal totals for those rows.
3. Standardised names to Title Case; corrected MATATHWADA to Marathwada and ORISSA to Odisha.
4. Made column headers consistent.
5. Set YEAR as whole numbers and rainfall values to 1 decimal place.
6. Validated that ANNUAL matches the sum of the 12 months (within 0.4 mm).

## Questions answered
1. Which sub-division gets the most and least rain? (Arunachal Pradesh most, West Rajasthan least)
2. Which years were driest and wettest? (1972 driest, 1961 wettest)
3. Which months matter most? (July, August, June; June-September is about 75% of annual rain)
4. Has rainfall changed over time? (No clear long-term trend)
5. Where does rainfall vary most year to year? (Saurashtra & Kutch, West Rajasthan, Arunachal Pradesh)

## Files
- Rainfall_India_Cleaned.xlsx: cleaned data with a Change Log sheet
- Week1_Final_Report_Indian_Rainfall.docx: full report

## Author
Anash B, B.Tech AI & Data Science, Dhaanish Chennai College of Engineering 





# Indian Rainfall Data Analysis

 Yuva Intern Data Analytics internship: Week 1 (find and clean data) and Week 2 (analyse with formulas).

## Dataset
- Rainfall in India (sub-division wise monthly rainfall, 1901-2015)
- Source: Kaggle (rajanand/rainfall-in-india), originally from the India Meteorological Department
- After cleaning: 4,108 rows x 19 columns (rainfall in mm)

## Week 2: Analyse with Formulas

### Formulas used (12)
| Function | Purpose | Result |
|---|---|---|
| SUM | Total of all annual rainfall values | 5,814,918.6 mm |
| AVERAGE | Average annual rainfall per record | 1,415.5 mm |
| MAX | Highest annual rainfall | 6,331.1 mm |
| MIN | Lowest annual rainfall | 62.3 mm |
| COUNTIF | Years of Kerala data | 115 |
| SUMIF | Total annual rainfall of Kerala | 336,431.1 mm |
| AVERAGEIF | Average annual rainfall of Kerala | 2,925.5 mm |
| COUNTIF | Records above 3000 mm | 341 |
| VLOOKUP | Average annual rainfall of Tamil Nadu | 943.7 mm |
| INDEX + MATCH | Sub-division with the highest record | Arunachal Pradesh |
| IF | Kerala above or below overall average | Above average |
| SUM ratio | Share of rainfall in June-September | 75.2% |

### Pivot tables (2)
1. Average ANNUAL rainfall by SUBDIVISION (sheet: Pivot_Subdivision)
2. Average ANNUAL rainfall by YEAR (sheet: Pivot_Year)

### Key findings
- Wettest sub-division: Arunachal Pradesh (3,426.2 mm a year on average)
- Driest sub-division: West Rajasthan (292.7 mm a year on average)
- Wettest year: 1961 (1,717.1 mm); driest year: 1972 (1,146.5 mm)
- About 75% of annual rainfall falls between June and September

## Files
- Rainfall_India_Cleaned.xlsx: cleaned data from Week 1 with a Change Log sheet
- Rainfall_Week2_Formulas.xlsx: formulas sheet and pivot tables
- Week1_Final_Report_Indian_Rainfall.docx: Week 1 report
- Week2_Analyse_with_Formulas_Report.docx: Week 2 report

## Author
Anash B, B.Tech AI & Data Science, Dhaanish Chennai College of Engineering
