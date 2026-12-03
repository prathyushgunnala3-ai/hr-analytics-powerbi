<div align="center">

# 👥 HR Analytics Dashboard

**A Power BI report with an accompanying employee-survey workbook for exploring workforce data.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![People Analytics](https://img.shields.io/badge/Domain-People%20Analytics-7C3AED?style=flat-square)

</div>

---

## 📌 Project Overview

This repository contains a Power BI report (`hrdashboard.pbix`) and an Excel workbook (`hrdata.xlsx`). The workbook includes a worksheet named `Data Professional Survey` with 631 rows and 28 columns, and serves as the supplied data file associated with the report.

The project demonstrates a dashboard workflow in which structured workforce/survey data is explored and presented through Power BI. The report's exact measures, filters, relationships, and visual definitions should be reviewed directly in Power BI Desktop before interpreting results.

## 🎯 Project Objectives

- Connect an Excel workbook to Power BI.
- Explore the supplied data professional survey dataset.
- Present selected workforce or survey measures through report visuals.
- Inspect data types, relationships, filters, and measure definitions.
- Communicate findings in a dashboard format.

## 🧰 Tools & Technologies

| Tool | Role |
|---|---|
| Microsoft Power BI Desktop | Report model, visuals, filters, and dashboard interaction |
| Microsoft Excel | Supplied tabular data source |
| `.pbix` | Power BI report file |
| `.xlsx` | Excel source workbook |

## 📂 Repository Contents

| File | Description |
|---|---|
| `hrdashboard.pbix` | Power BI report |
| `hrdata.xlsx` | Excel workbook containing the `Data Professional Survey` worksheet |

## 🔄 Suggested Review Workflow

1. Inspect `hrdata.xlsx` and review the column names in `Data Professional Survey`.
2. Open `hrdashboard.pbix` in Power BI Desktop.
3. Review the model view to understand tables and relationships.
4. Inspect report pages, slicers, filters, and visual interactions.
5. Review measures and calculated columns to understand how reported values are defined.
6. Refresh the report after confirming that its source points to the included Excel workbook.

## 🚀 Getting Started

1. Clone or download this repository.
2. Keep `hrdashboard.pbix` and `hrdata.xlsx` in the same local project folder.
3. Open `hrdashboard.pbix` in Microsoft Power BI Desktop.
4. If Power BI reports a missing source, use **Transform data → Data source settings** to reconnect it to `hrdata.xlsx`.
5. Apply changes and select **Refresh**.
6. Review the report pages and validate the underlying fields and measures.

## 💡 Skills Demonstrated

- Power BI report navigation and interaction
- Excel-to-Power BI data connection
- Data model and relationship inspection
- Dashboard interpretation and analytical communication
- Data validation and metric review

## ⚠️ Project Limitations

- The dashboard is based on the fields and records available in the supplied survey workbook; it may not represent the wider data-professional workforce.
- Survey responses may be affected by sampling bias, self-reporting, and differences in respondent backgrounds.
- Findings are descriptive and show patterns in the collected responses; they do not establish that one factor causes another.
- Conclusions depend on the measures, filters, and data model implemented in the Power BI report.
- The report may need its data source reconnected or refreshed in another environment before all visuals display correctly.

## 📄 License

No license file was included with the supplied project files. Add a `LICENSE` file if you want to specify reuse and distribution permissions.
