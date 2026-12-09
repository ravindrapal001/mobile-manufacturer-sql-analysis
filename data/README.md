# Mobile Manufacturer SQL Server Project — Source Data

## 1. About This Folder

This folder contains the six original CSV datasets used in the Mobile Manufacturer Sales & Customer Analysis project.

These datasets represent a relational database consisting of five dimension tables and one fact table. They will be used to build and analyse the Mobile Manufacturer database using Microsoft SQL Server and T-SQL.

## 2. Source Datasets

### 1. dim_customer.csv

**Table Name:** DIM_CUSTOMER

**Description:** Contains customer information.

**Columns:**
- Customer_ID
- Customer_Name
- Email
- Phone

### 2. dim_date.csv

**Table Name:** DIM_DATE

**Description:** Contains date-related information for analysing historical sales trends.

**Columns:**
- DATE
- YEAR
- QUARTER
- MONTH

### 3. dim_location.csv

**Table Name:** DIM_LOCATION

**Description:** Contains geographical information associated with customer transactions.

**Columns:**
- Location_ID
- ZipCode
- Country
- State
- City

### 4. dim_manufacturer.csv

**Table Name:** DIM_MANUFACTURER

**Description:** Contains information about mobile phone manufacturers.

**Columns:**
- Manufacturer_ID
- Manufacturer_Name

### 5. dim_model.csv

**Table Name:** DIM_MODEL

**Description:** Contains mobile phone model details, pricing and manufacturer references.

**Columns:**
- Model_ID
- Model_Name
- Unit_Price
- Manufacturer_ID

### 6. fact_transactions.csv

**Table Name:** FACT_TRANSACTIONS

**Description:** Contains mobile phone sales transaction records, including customer, model, location, date, total price and quantity information.

**Columns:**
- Model_ID
- Customer_ID
- Location_ID
- Date
- TotalPrice
- Quantity

## 3. Database Architecture

The project follows a relational database structure consisting of:

**Dimension Tables:**
1. DIM_CUSTOMER
2. DIM_DATE
3. DIM_LOCATION
4. DIM_MANUFACTURER
5. DIM_MODEL

**Fact Table:**
1. FACT_TRANSACTIONS

The FACT_TRANSACTIONS table connects to the customer, model, location and date dimensions. The DIM_MODEL table connects to DIM_MANUFACTURER.

## 4. Project Usage

These six datasets will be used for:

- Creating and populating the SQL Server database.
- Understanding relational database architecture.
- Identifying primary keys and foreign key relationships.
- Performing data profiling and data quality checks.
- Analysing mobile manufacturer sales performance.
- Evaluating mobile model demand and pricing.
- Analysing customer purchasing behaviour.
- Performing geographical and historical sales analysis.
- Solving the original business questions.
- Developing additional business insights using advanced SQL.

## 5. Technology Stack

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- T-SQL
- CSV Datasets
- GitHub

## 6. Data Privacy Notice

The DIM_CUSTOMER dataset contains personally identifiable customer information, including customer names, email addresses and phone numbers.

Raw customer information must not be exposed in a public repository. Sensitive data should be removed, masked or replaced with anonymised sample records before public distribution.

## 7. Project Information

**Project:** Mobile Manufacturer Sales & Customer Analysis

**Database:** Cellphones Information

**Project Type:** SQL Server Data Analytics Portfolio Project

**Learning Plan:** 15-Day SQL Server Project

**Purpose:** To demonstrate practical SQL Server, data analysis, relational database and business problem-solving skills.
