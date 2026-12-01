# SAP Finance – Management P&L and Cost Center Performance Analytics

## Project Overview

This project focuses on developing a **SAP Finance Management P&L and Cost Center Performance Analytics** solution using Azure Databricks, SQL, Python, and Power BI.

The objective is to process SAP financial data, transform it into analytical datasets, and build interactive Power BI dashboards to support financial reporting and business analysis.

## Technologies Used

- **Azure Databricks** – Data processing and transformation
- **SQL** – Data extraction, querying, and transformation
- **Python** – Data processing and validation
- **Power BI** – Interactive dashboards and visualisation
- **DAX** – Calculated measures and KPIs

## Project Workflow

The project follows a layered data-processing approach:

1. **Raw Layer**
   - Load source SAP financial data into Databricks.
   - Perform initial data ingestion.

2. **Preparatory Layer**
   - Clean and standardise the data.
   - Apply required transformations and business rules.
   - Prepare datasets for analytical processing.

3. **Serving Layer**
   - Create analytical fact and dimension tables.
   - Prepare final datasets for reporting.
   - Validate the transformed data.

4. **Power BI Reporting**
   - Connect the prepared datasets to Power BI.
   - Create relationships and DAX measures.
   - Develop interactive financial dashboards.

## Key SAP Data Sources

The project uses SAP financial data sources, including:

- FAGLFLEXA
- BKPF
- BSEG

## Power BI Dashboard Modules

The project includes the following reporting areas:

- **Management P&L Analysis** – Financial performance and profitability.
- **Monthly Expenditure Analysis** – Monthly spending trends.
- **Journal Analysis** – Journal entries and posting analysis.
- **General Ledger and Profit Center Analysis** – Financial analysis by ledger and profit center.

## Key Performance Indicators

The dashboards support analysis of metrics such as:

- Revenue
- Cost of Sales
- Gross Margin
- Operating Result
- Journal Volume
- Manual Journals
- Backdated Postings
- Reversals

## Repository Structure

```text
SAP-Finance-Management-PL/
│
├── README
