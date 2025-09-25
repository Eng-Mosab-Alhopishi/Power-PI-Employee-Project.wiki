# Data Dictionary

This document provides a detailed description of each data field used in the analysis. Understanding these fields is crucial for interpreting the dashboard's insights correctly.

| Field Name      | Data Type       | Description                                                                 | Example          |
|-----------------|-----------------|-----------------------------------------------------------------------------|------------------|
| `Employee ID`   | Whole Number    | A unique numerical identifier assigned to each employee after cleaning.     | `2002`           |
| `Full Name`     | Text            | The full name of the employee. This field was later split.                  | `Kai Le`         |
| `FirstName`     | Text            | The first name of the employee, extracted from `Full Name`.                 | `Kai`            |
| `LastName`      | Text            | The last name of the employee, extracted from `Full Name`.                  | `Le`             |
| `Job Title`     | Text            | The employee's official job position within the company.                    | `Controls Engineer`|
| `Department`    | Text            | The department in which the employee works.                                 | `Engineering`    |
| `Business Unit` | Text            | The specific business unit the employee is a part of.                       | `Manufacturing`  |
| `Gender`        | Text            | The gender identity of the employee.                                        | `Male`           |
| `Ethnicity`     | Text            | The ethnic background of the employee.                                      | `Asian`          |
| `Age`           | Whole Number    | The age of the employee in years.                                           | `47`             |
| `Age (bins)`    | Text (Grouped)  | Age groups created in 10-year increments for demographic analysis.          | `40-50`          |
| `Hire Date`     | Date            | The date the employee was hired. Used for trend analysis.                   | `2022-02-05`     |
| `Annual Salary` | Fixed Decimal   | The employee's annual salary in USD.                                        | `92368.00`       |
| `Bonus %`       | Percentage      | The bonus an employee is eligible for, expressed as a percentage of salary. | `24%`            |
| `Country`       | Text            | The country where the employee is based.                                    | `United States`  |
| `City`          | Text            | The city where the employee is based.                                       | `Columbus`       |