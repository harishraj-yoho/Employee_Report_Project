summary = """
# Employee Salary Analysis – Summary of Findings

## Problem Statement
The objective is to analyse employee salary data
and identify salary differences across departments
and cities.

## Dataset
The dataset contains 8 employee records and 5 columns:
ID, name, department, salary and city.

## Key Insights
1. Finance has the highest average salary at ₹90,000,
   but it contains only one employee.
2. IT has the highest average salary among departments
   with multiple employees, approximately ₹67,667.
3. Mumbai has the highest average city salary at ₹69,000.
   Sales has the lowest department average at ₹41,000.

## Recommendations
1. Review salary differences considering employee roles
   and experience.
2. Collect more employee data for better analysis.

## Limitations
The dataset contains only 8 employees.
Experience, designation and performance data are missing.
The results are preliminary.


"""

with open("summary.md", "w", encoding="utf-8") as file:
    file.write(summary)

print("Summary file created successfully")