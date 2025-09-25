# ETL & Data Transformation Process

The accuracy of this dashboard relies on a rigorous Extract, Transform, and Load (ETL) process performed in **Power Query Editor**. This process converted the raw source data into a clean, reliable, and analysis-ready dataset.

The following steps were executed in sequence:

### 1. Data Extraction
-   **Source:** The initial data was loaded from a CSV file (`Employee Sample Data 1.csv`).

### 2. Data Transformation & Cleaning
-   **Remove Blank Rows:** The "Remove Blank Rows" function was applied to eliminate any empty, non-data rows from the dataset.
-   **Promote Headers:** The first row of the data was promoted to become the column headers.
-   **Correct Data Types:** Each column's data type was manually verified and set to the appropriate format (e.g., `Hire Date` to Date, `Annual Salary` to Fixed Decimal, `Age` to Whole Number). This is a critical step for enabling accurate calculations.
-   **Handle Duplicates:** To ensure data integrity, duplicate records were removed using the `Employee ID` as the unique key. This guarantees that each employee is represented only once.
-   **Clean `Employee ID` Column:** The text prefix "E" was removed from the `Employee ID` column using the "Replace Values" function. The column's data type was then converted to Whole Number.
-   **Split `Full Name` Column:** The `Full Name` column was split into `FirstName` and `LastName` columns by the space delimiter for more granular analysis.
-   **Create Age Groups:** A new grouped column, `Age (bins)`, was created from the `Age` column. Employees were grouped into 10-year bins (e.g., 20-30, 30-40) to facilitate demographic analysis.
-   **Remove Irrelevant Columns:** The `Exit Date` column was removed to focus the analysis on the current and past workforce without complicating the model with active/inactive status at this stage.

### 3. Data Loading
-   After all transformations were applied, the cleaned and processed table was loaded into the Power BI data model, ready for visualization and DAX calculations.