# Power BI Dashboard Documentation

## Overview

The Project Performance Dashboard was developed using Microsoft Power BI to monitor project performance across cost, schedule, and risk dimensions.

## Dashboard Pages

### 1. Executive Dashboard

Provides an overview of project performance through key indicators, including:

- Total Estimated Cost
- Actual Cost
- Cost Variance
- Cost Overrun
- On Time & Within Budget

### 2. Cost Analyst

Focuses on project cost performance through:

- Estimated Cost vs Actual Cost
- Cost Breakdown by Category
- Cost Variance by Project
- Project Cost Details

### 3. Schedule & Risk

Monitors schedule performance and project-related risks through:

- Project Progress Trends
- Project Status Distribution
- Delay Reasons
- Project Risk Scores

### 4. Project Detail

Provides detailed project information, including project name, project type, factory location, project status, estimated cost, actual cost, and cost variance.

## Data Model

The Power BI model consists of three main tables:

- Project Master
- Time Progress
- Cost Detail

Project Master acts as the central table and connects to Time Progress and Cost Detail through Project ID.

## Measures

The dashboard includes calculated measures for cost performance, schedule performance, project counts, and risk indicators.

Detailed calculation logic is documented in [Business Rules](../Documentation/business-rules.md).

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX

## Screenshots

Dashboard screenshots are stored in the `screenshots` folder.

## Related Documentation

- [Data Dictionary](../Documentation/data-dictionary.md)
- [Business Rules](../Documentation/business-rules.md)
- [Dataset Documentation](../Dataset/README.md)
