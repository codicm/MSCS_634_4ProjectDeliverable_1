# Deliverable 1: Data Collection, Cleaning, and Exploration

## Dataset Summary
This project uses a healthcare dataset stored in `healthcare_dataset.csv`.

- Total records (raw): 55,500
- Total attributes: 15
- Data types included: numerical, categorical, and date fields
- Domain relevance: hospital admissions, diagnoses, billing, and treatment outcomes

The dataset is appropriate for data mining because it is large, multi-attribute, and realistic for operational and clinical analytics.

## Key Insights from Analysis
- The dataset had no missing values across all columns.
- There were 534 duplicate rows, which were removed during cleaning.
- The cleaned dataset contains 54,966 records.
- `Length of Stay` (engineered feature) ranges from 1 to 30 days, with an average around 15.5 days.
- Category distributions (admission type, condition, insurance provider, test results) are relatively balanced.
- Correlations between `Age` and `Billing Amount` / `Length of Stay` are very weak, indicating that outcomes likely depend on combined effects of multiple features rather than a single variable.

## Major Steps in Data Cleaning and Exploration
1. Loaded and inspected the dataset structure using Pandas (`shape`, `columns`, `dtypes`, and preview rows).
2. Performed data quality checks for missing values and duplicates.
3. Standardized text formatting in selected categorical/text columns to reduce noise from inconsistent casing.
4. Removed exact duplicate records.
5. Converted `Date of Admission` and `Discharge Date` to datetime format.
6. Engineered a new feature: `Length of Stay = Discharge Date - Date of Admission`.
7. Validated post-cleaning quality (no missing values introduced, no negative stay durations).
8. Conducted EDA with Seaborn/Matplotlib:
   - Histograms for numerical distributions (`Age`, `Billing Amount`, `Length of Stay`)
   - Count plots for key categorical variables
   - Boxplots for billing and stay length by admission type
   - Bar chart for average billing by medical condition
   - Correlation heatmap for numerical features

## Challenges Encountered and How They Were Addressed
- Challenge: Inconsistent text casing in names and other string fields (e.g., mixed uppercase/lowercase).
  - Resolution: Applied string normalization (`strip`, `title`, `upper`, `capitalize`) to relevant columns.

- Challenge: Duplicate records could bias descriptive statistics and later models.
  - Resolution: Identified duplicates with `duplicated()` and removed them using `drop_duplicates()`.

- Challenge: Date fields were initially text and not analysis-ready.
  - Resolution: Converted to datetime using `pd.to_datetime(..., errors='coerce')` and validated resulting values.

- Challenge: Need to ensure engineered stay duration is valid.
  - Resolution: Calculated `Length of Stay` and checked for invalid negative durations (none found).

## Files in This Deliverable
- `Deliverable1_Healthcare_Data_Cleaning_EDA.ipynb`: full code, outputs, and analysis
- `healthcare_dataset.csv`: source dataset
- `README.md`: concise summary, workflow, and challenges
