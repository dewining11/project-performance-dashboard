# Data Dictionary

## Overview

This document describes the data model used in the Project Performance Dashboard.

The Power BI data model consists of three main tables: Project Master, Time Progress, and Cost Detail. Each table serves a different analytical purpose in monitoring project performance.

## 1. Project Master

Stores the main information and attributes of each project.

| Field | Description |
|---|---|
| Departemen | Department responsible for the project. |
| Estimasi Durasi (hari) | Planned project duration in days. |
| Jenis Proyek | Project classification. |
| Lokasi Pabrik | Factory location associated with the project. |
| Nama Proyek | Project name. |
| Project ID | Unique project identifier. |
| Status Proyek | Current project status. |
| Tanggal Mulai Aktual | Actual project start date. |
| Tanggal Mulai Rencana | Planned project start date. |
| Tanggal Selesai Aktual | Actual project completion date. |
| Tanggal Selesai Rencana | Planned project completion date. |

## 2. Time Progress

Stores project progress and schedule-related information over time.

| Field | Description |
|---|---|
| Alasan Delay | Recorded reason for project delay. |
| Durasi Aktual (hari) | Actual duration recorded. |
| Estimasi Durasi (hari) | Estimated duration. |
| Periode | Reporting period. |
| Progress (%) | Recorded project progress percentage. |
| Project ID | Project identifier used to connect with Project Master. |
| Time ID | Time progress record identifier. |

## 3. Cost Detail

Stores project cost information and cost records.

| Field | Description |
|---|---|
| Biaya Aktual (Rp) | Actual recorded project cost. |
| Cost ID | Cost record identifier. |
| Estimasi Biaya (Rp) | Estimated project cost. |
| Kategori Biaya | Project cost category. |
| Periode Pencatatan | Cost recording period. |
| Project ID | Project identifier used to connect with Project Master. |

## 4. Data Model Relationships

The model uses Project Master as the central project information table.

- Project Master (1) to Time Progress (*).
- Project Master (1) to Cost Detail (*).

The relationships use Project ID as the connecting field.

## 5. Notes

- Field descriptions are based on the available Power BI data model.
- Calculated measures are documented separately in the business rules.
- Data types and additional field definitions can be expanded based on the underlying source data.
