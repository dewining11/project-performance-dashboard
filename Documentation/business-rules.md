# Business Rules

## Overview

This document describes the business rules and calculation logic used in the Project Performance Dashboard.

The dashboard focuses on three main analytical areas:

- Project performance monitoring.
- Project cost analysis.
- Project schedule and risk monitoring.

## 1. Project Performance

Project performance is monitored using project information stored in the Project Master table.

Key indicators include:

- **Total Proyek:** Counts the projects recorded in the Project Master table.
- **Status Proyek:** Describes the current status of each project.
- **Jumlah Tepat Waktu & Sesuai Anggaran:** Measures projects meeting both schedule and budget performance criteria.
- **Tingkat Tepat Waktu & Sesuai Anggaran:** Represents the percentage of projects meeting both criteria.

## 2. Cost Analysis

Cost analysis compares estimated project costs with actual recorded costs.

### Total Estimasi Biaya

Represents the total estimated cost recorded in Cost Detail.

### Total Biaya Aktual

Represents the total actual cost recorded in Cost Detail.

### Cost Variance

Measures the difference between actual cost and estimated cost.

Proposed calculation:

`Cost Variance = Actual Cost - Estimated Cost`

Interpretation:
- Positive: Actual cost exceeds estimated cost.
- Negative: Actual cost is below estimated cost.
- Zero: Actual cost equals estimated cost.

### % Cost Overrun

Measures the percentage difference between actual and estimated costs.

Proposed calculation:

`% Cost Overrun = (Cost Variance / Estimated Cost) × 100`

A positive result indicates a cost overrun, while a negative result indicates spending below the estimate.

## 3. Schedule Analysis

Schedule performance compares estimated project duration with actual project duration.

### Estimasi Durasi

Represents the planned project duration in days.

### Durasi Aktual

Represents the actual recorded project duration in days.

### Schedule Variance

Measures the difference between actual and estimated duration.

Proposed calculation:

`Schedule Variance = Actual Duration - Estimated Duration`

Interpretation:
- Positive: Project duration exceeds the estimate.
- Negative: Project duration is shorter than the estimate.
- Zero: Actual duration matches the estimate.

### Keterlambatan Waktu

Measures the difference between actual and estimated project duration when the actual duration exceeds the estimate.

### Keterlambatan Waktu %

Represents the delay relative to the estimated duration.

## 4. Risk Analysis

Risk-related indicators support the identification and monitoring of project performance risks.

Key indicators include:

- Alasan Delay
- Skor Risiko
- Tingkat Tepat Waktu & Sesuai Anggaran

Risk scores and performance classifications follow the calculation logic implemented in the Power BI model.

## 5. Reporting Principles

- Cost calculations are based on records available in Cost Detail.
- Schedule calculations are based on records available in Time Progress and Project Master.
- Project-level analysis uses Project ID relationships.
- Cost and schedule performance should be evaluated separately.
- Missing values should not automatically be interpreted as zero.
- Calculated indicators must follow their implemented DAX definitions.

## 6. Documentation Notes

The formulas described as proposed calculations must be verified against the actual DAX measures before being treated as final business rules.

The dashboard reports project performance based on the available dataset and its recorded information.
