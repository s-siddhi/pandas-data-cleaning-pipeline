### New Zealand Enterprise Survey: Production Data Cleaning Pipeline

### Project Overview
An automated **Python & Pandas data cleaning pipeline** that standardizes over 55,000 rows of economic survey data (2013–2024). The pipeline ingestion processes messy raw records, resolves character formatting issues, handles data-privacy suppression flags, and outputs a database-ready asset.

### Tech Stack
 **Language:** Python
 **Library:** Pandas
 **Environment:** Jupyter Notebook / VS Code

### Steps Implemented

1. **Ingestion & Diagnostic Audit:** Loaded the 55k row panel dataset using relative paths and isolated column structural errors (`df.info()`).
2. **Character Punctuation Stripping:** Cleansed the `Value` column by removing formatting commas globally via `.str.replace()`.
3. **Type Casting & Privacy Vector Parsing:** Coerced the column to a `float64` data type. Used `pd.to_numeric(errors='coerce')` to automatically isolate alphanumeric data-suppression markers (`'C'` and `'S'`) into standard `NaN` values.
4. **Categorical String Standardization:** Applied `.str.strip()` to core text classification attributes to eliminate trailing white spaces and prevent artificial duplicates.
5. **Statistical Group Imputation:** Avoided row deletion shortcuts. Utilized `df.groupby().transform()` to fill empty data blocks using the calculated historical **median** specific to each financial variable category.
6. **Index Repair & Quality Assurance:** Reset the broken internal pointer sequence array using `.reset_index(drop=True)` and ran a final validation scan to guarantee a 0-null state.
7. **Directory Export:** cleanly exported the tidy data asset as `cleaned_annual_enterprise_survey_data.csv`.

### The Quality Delta (Before vs. After)
 **Initial 'Value' Column Type:** Object (String Text)
 **Cleaned 'Value' Column Type:** float64 (True Numeric Float)
 **Data Volume Preserved:** 100% (All 55,620 rows successfully retained via group median imputation)
 **Remaining Missing Values:** 0 (Perfect Data Integrity)

1. Clone the repository: `git clone https://github.com/your-username/your-repo-name.git`
2. Open `notebooks/data_cleaning_pipeline.ipynb` in VS Code and click **Run All**.