# HR Analytics & Employee Attrition

**Portfolio project** | **Power BI people analytics project** | **Status: Planned**

## Executive Summary

A people analytics project planned to explore workforce composition, employee movement, and attrition patterns. The objective is to provide an evidence-led view of where employee exits are concentrated and which workforce segments warrant further investigation.

> **Project status:** This repository currently documents the project scope and intended approach. The analysis/application, source data, results, and screenshots will be added as the work is completed. No findings or business impact are claimed at this stage.

## Business Context

HR teams need consistent visibility into workforce composition and employee exits. Overall attrition alone can hide differences by department, tenure, role, or other available employee attributes.

## Analytical / Development Objectives

- Prepare employee-level data with a documented definition of the reporting population.
- Establish transparent headcount and attrition measures.
- Compare attrition across relevant workforce segments.
- Create a Power BI report that supports responsible, aggregate-level HR analysis.

## Key Business Questions

- What is the overall employee count and attrition rate?
- How does attrition vary by department, role, or tenure band?
- Which employee segments account for the largest share of exits?
- How does workforce composition differ across departments?
- Are there meaningful patterns across available demographic or job-related fields?

## Tools & Technology

`Power BI`  |  `Power Query`  |  `DAX`  |  `Data modelling`  |  `Dashboard design`

## Methodology

- Review the employee record grain, date fields, status definitions, and missing values.
- Use Power Query for documented cleaning, standardisation, and derived categories.
- Design a suitable model and define measures in DAX.
- Build summary and drill-down report pages with consistent filters.
- Use aggregate comparisons and avoid interpreting association as proof of causation.

## KPI & Metric Framework

The following measures are proposed for the project. Final definitions will be aligned with the selected dataset, business rules, and available fields.

- Headcount: count of employees in the defined reporting population.
- Attrition Count: count of employees classified as exits under the documented status rule.
- Attrition Rate: attrition count divided by the clearly defined eligible employee population; document the denominator and period.
- Average Tenure: average service duration for records with valid start and end/current dates.
- Department Share: department headcount divided by total headcount.

## Planned Deliverables

- Prepared employee dataset and transformation notes.
- Power BI data model and documented DAX measures.
- Workforce overview and attrition analysis report pages.
- Definitions, limitations, and responsible interpretation notes.

## Quality Assurance & Validation

- Confirm employee identifiers and the expected row grain.
- Reconcile headcount and exit counts to source categories.
- Check date logic, blank dates, and denominator choices.
- Validate totals across report filters and drill-downs.

## How the Work Can Support Decisions

- Identify workforce segments for deeper qualitative investigation.
- Support HR planning discussions with clearly defined measures.
- Avoid using descriptive patterns as standalone evidence for individual employment decisions.

## Proposed Repository Structure

The structure below is a target organisation, not a claim that these files or folders already exist.

```
hr-analytics-employee-attrition/
|-- data/                 # Source/sample data (only where redistribution is permitted)
|-- analysis/             # Queries, notebooks, or analysis files
|-- outputs/              # Final reports, exports, or screenshots
|-- documentation/        # KPI definitions, data dictionary, and notes
|-- README.md
```

## Development Roadmap

- Confirm dataset, reporting period, and attrition definition.
- Prepare the model and validate measures.
- Build and test report pages.
- Publish documented findings and screenshots after completion.

## Project Notes

- Dataset and source attribution will be documented when selected.
- Any assumptions, exclusions, and data-quality limitations will be stated.
- Results will be added only after they have been produced and validated.
- Sensitive or restricted data will not be committed to this public repository.

## Author

**Mayank**

- GitHub: [@Mayank422197](https://github.com/Mayank422197)
- Portfolio: [mayank422197.github.io](https://mayank422197.github.io/)

---

*This README will be updated as the project moves from planning to implementation and final analysis.*