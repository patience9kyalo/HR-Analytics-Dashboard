# HR Analytics Dashboard

An interactive Tableau HR analytics dashboard for exploring employee attrition and workforce trends.

![HR Analytics Dashboard](assets/hr-dashboard.png)

## Dashboard Overview

The Tableau workbook, `HR Analytics Dashboard.twb`, contains the **HR Dashboard** and the following analysis sheets:

- Employee attrition by gender and age group
- Attrition by gender
- Department-wise attrition
- Education field-wise attrition
- Job satisfaction ratings
- Key HR metrics
- Number of employees by age

## Key Metrics

The dashboard includes calculated measures for:

- Employee attrition count
- Attrition rate
- Active employee count

## Data Source

The workbook uses an Excel data source named **HR Data**:

The Excel file is not currently included in this repository. Download or create `HR Data.xlsx`, add it to Tableau.

## Requirements

- Tableau Desktop
- Microsoft Excel or a compatible data source file containing the `HR data` worksheet

## Getting Started

1. Clone this repository:

   ```bash
   git clone https://github.com/patience9kyalo/HR-Analytics-Dashboard.git
   cd HR-Analytics-Dashboard
   ```

2. Open `HR Analytics Dashboard.twb` in Tableau Desktop.

3. If Tableau cannot find the data source, select **Data > HR Data > Edit Data Source** and update the Excel file path.

4. Open the **HR Dashboard** sheet to view the dashboard.

## Repository Contents

| File | Description |
| --- | --- |
| `HR Analytics Dashboard.twb` | Tableau workbook containing the dashboard and worksheets |
| `~Book1__14688.twbr` | Empty temporary Tableau workbook recovery file |
