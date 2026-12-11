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
