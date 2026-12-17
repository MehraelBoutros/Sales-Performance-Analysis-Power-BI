
# Data Cleaning & Quality Documentation

## Tool Used
Microsoft Power BI – Power Query Editor.

## 1. Data Type Validation

Reviewed the data types of all relevant columns and ensured that each field had an appropriate type based on its business meaning.

## 2. Text Cleaning

Applied the Trim transformation to text columns to remove unnecessary leading and trailing spaces.

## 3. Missing Values Treatment

Missing values were identified in four columns:

| Column | Treatment | Reason |
|---|---|---|
| ADDRESSLINE2 | None | The second address line is optional. |
| STATE | Unknown | The original value was unavailable. |
| POSTALCODE | Unknown | No verified postal code was available. |
| TERRITORY | Derived from COUNTRY | Used the country-to-territory mapping applied during transformation. |

## 4. Duplicate Check

Checked the dataset for duplicate records.

Result: No duplicate records were identified.

## 5. Data Validation

Reviewed the transformed data to ensure that values and formats were suitable for the intended analysis.

## 6. Final Outcome

The data preparation process improved consistency, readability, and analytical usability before dashboard development.
