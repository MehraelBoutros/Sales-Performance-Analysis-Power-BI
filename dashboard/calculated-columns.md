
# Calculated Columns Documentation

This section documents the additional calculated fields created during the data transformation stage in Power BI.

## 1. Calculated Sales

A new Calculated Sales column was created to investigate discrepancies between the original SALES field and the expected sales calculation based on quantity and unit price.

### Purpose
- Compare source sales values with calculated values.
- Investigate potential inconsistencies.
- Support sales data validation.

The original SALES column was retained for comparison.

Note: The exact calculation formula and the final business definition should be documented after validation.

## 2. Full Customer Name

The CONTACTFIRSTNAME and CONTACTLASTNAME columns were combined into a new Full Customer Name field.

### Purpose
- Simplify customer identification.
- Improve table readability.
- Support customer-level analysis and reporting.
