# MERGEFLOW AI
### AI-Powered Data Integration & Consolidation Assistant

**MERGEFLOW AI** is a Python-based desktop application designed to simplify multi-file Excel and CSV data integration through intelligent column recognition, AI-assisted mapping, data validation, and automated consolidation.

It helps data analysts combine data from multiple sources into a standardized dataset while maintaining transparency, accuracy, and analyst control throughout the workflow.

---

## Project Overview

Organizations often receive data from multiple branches, departments, or systems in different file formats and column structures.

Combining this data manually can be time-consuming and may introduce inconsistencies.

MERGEFLOW AI provides an intelligent workflow to:

- Import multiple Excel and CSV files.
- Analyze and recognize different column names.
- Generate intelligent column mapping suggestions.
- Review and approve mapping decisions.
- Consolidate data into a standardized structure.
- Detect data quality issues.
- Export consolidated results.

The application is designed as an **analyst productivity and data automation tool**, supporting analysts in handling repetitive data integration tasks more efficiently.

---

## Application Screenshots

### 1. Dashboard

![MERGEFLOW AI Dashboard](screenshots/01_Dashboard.png)

### 2. Data Import

![Data Import](screenshots/02_Data_Import.png)

### 3. AI Mapping

![AI Mapping](screenshots/03_AI_Mapping.png)

### 4. Mapping Review

![Mapping Review](screenshots/04_Mapping_Review.png)

### 5. Consolidated Data

![Consolidated Data](screenshots/05_Consolidated_Data.png)

### 6. Data Validation

![Data Validation](screenshots/06_Data_Validation.png)

### 7. Pipeline Summary

![Pipeline Summary](screenshots/07_Pipeline_Summary.png)

---

## Key Features

### 1. Multi-File Data Import
- Import multiple Excel and CSV files.
- Support for different source structures.
- Read data from multiple files for integration.

### 2. Intelligent Column Recognition
- Analyze source column names.
- Generate standardized field mapping suggestions.
- Use column context, data types, and sample values to support matching.

### 3. AI-Assisted Data Mapping
- Intelligent mapping suggestions.
- Confidence-based mapping decisions.
- Automatic approval for high-confidence matches.
- Manual review for uncertain matches.

### 4. Analyst Review & Control
- Review suggested mappings.
- Approve or reject mapping decisions.
- Handle ambiguous column matches.
- Identify potential duplicate target mappings.

### 5. Automated Data Consolidation
- Combine data from multiple files.
- Standardize column structures.
- Generate a unified dataset.
- Maintain source traceability.

### 6. Data Validation
- Identify missing values.
- Detect duplicate records.
- Highlight data quality issues.
- Support reliable consolidated output.

### 7. Pipeline Summary & Reporting
- Review consolidation results.
- View processing summaries.
- Export consolidated data to Excel.

---

## Application Workflow

1. Import multiple Excel or CSV files.
2. Analyze source columns and data structures.
3. Generate AI-assisted mapping suggestions.
4. Review and approve mapping decisions.
5. Consolidate data into a standardized dataset.
6. Run data validation checks.
7. Review pipeline summary and export results.

---

## Sample Output

A sample consolidated Excel output is available in the repository:

**[View Sample Consolidated Output](sample_output/)**

The sample demonstrates how data from multiple source files can be combined into a standardized dataset.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| CustomTkinter | Desktop GUI |
| Pandas | Data processing and consolidation |
| OpenPyXL | Excel file handling |
| Sentence Transformers | Semantic similarity support |
| RapidFuzz | Fuzzy column matching |
| SQLite | Local database management |
| ReportLab | PDF report generation |
| PyInstaller | Windows executable packaging |

---

## Application Type

- Desktop Application
- Data Integration & Consolidation
- AI-Assisted Column Mapping
- Data Quality Validation
- Workflow Automation

---

## Project Information

**Project Name:** MERGEFLOW AI  
**Version:** 1.0.0  
**Developer:** Ali Faraz  
**Focus Areas:** Data Analytics | Python | SQL | Excel | Power BI | AI | Automation

---

## Important Note

MERGEFLOW AI is designed to assist data analysts with repetitive data integration and consolidation tasks. Mapping suggestions are intended to support analyst decisions, with manual review available for uncertain matches.

