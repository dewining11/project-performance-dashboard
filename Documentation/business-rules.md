# Business Rules

## Overview

This document defines the business logic and calculation rules used in the Project Performance Dashboard.

The rules are intended to ensure consistency in cost analysis, schedule monitoring, and project performance reporting.

## 1. Cost Analysis

Cost-related calculations will be based on the available BOQ data.

Potential analytical indicators include:

- Total Estimated Cost
- Cost Distribution
- Cost by Project Activity
- Cost by Work Category

The calculation methods will follow the actual BOQ structure and available cost fields.

## 2. Schedule Analysis

Schedule-related analysis will be based on the project Gantt Chart.

Potential analytical indicators include:

- Planned Project Duration
- Activity Duration
- Project Start and End Dates
- Activity Distribution by Schedule

## 3. Project Performance

Project performance indicators will only be calculated when the required source information is available.

Planned and actual performance must be distinguished clearly.

## 4. Data Limitations

- Actual expenditure will not be assumed from estimated BOQ costs.
- Actual progress will not be assumed from planned schedule information.
- Delays will only be calculated when sufficient actual schedule information is available.
- Risk levels will not be assigned without documented risk criteria.

## 5. Reporting Principles

- All calculations must be traceable to source data.
- Units and date formats must remain consistent.
- Missing information must not be treated as zero without justification.
- Dashboard indicators must reflect the actual information available in the source datasets.
