# Data-analysis-project
# Quantitative Analysis of Snack Food Transaction Data

## Project Overview

This analysis examines transaction data and purchasing data to identify purchasing patterns, product performance metrics, and customer behavior insights. The dataset contains detailed transaction records and purchasing records including product information, store locations, and sales figures across multiple product categories.

## Key Features

- **Data Processing Pipeline**: Automated data cleaning and transformation workflow using R
- **Transaction Analysis**: Comprehensive examination of 264,836 transaction records
- **Product Performance Tracking**: Analysis of over 114 unique product SKUs
- **Temporal Analysis**: Date-based transaction patterns and trends
- **Store Performance Metrics**: Evaluation across 272 store locations

## Technology Stack

| Component | Technology |
|-----------|------------|
| Programming Language | R |
| Data Manipulation | `dplyr`, `data.table` |
| Data Import | `readxl`, `readr` |
| Visualization | `ggplot2` |
| File Format | Jupyter Notebook (.ipynb) |

## Data Schema

| Column Name | Description | Data Type |
|-------------|-------------|-----------|
| DATE | Transaction date | Date |
| STORE_NBR | Store identifier | Numeric |
| LYLTY_CARD_NBR | Customer loyalty card number | Numeric |
| TXN_ID | Transaction identifier | Numeric |
| PROD_NBR | Product identifier | Numeric |
| PROD_NAME | Product description | Character |
| PROD_QTY | Quantity purchased | Numeric |
| TOT_SALES | Total sales amount | Numeric |

## Data Quality Observations

- **Missing Values**: 0 null values detected across all columns
- **Data Completeness**: Complete records across all 8 fields
- **Product Categories**: 114 unique product variations in the snack category
- **Date Range**: Transactions spanning multiple years (2018-2019)

## Key Metrics

- **Total Records**: 264,836 transactions
- **Unique Products**: 114 distinct SKUs
- **Store Range**: 1-272 store locations
- **Transaction Range**: 1-2,415,841 unique transaction IDs

## Analysis Capabilities

### Product Analysis
- Identify top-performing products by sales volume
- Analyze product name patterns and categorization
- Evaluate product quantity distribution patterns

### Customer Behavior
- Track loyalty card usage patterns
- Identify repeat purchase behavior
- Analyze purchase frequency and basket size

### Store Performance
- Compare store-level sales metrics
- Identify regional trends and patterns
- Evaluate store performance variations

## Usage Instructions

### Prerequisites
```r
# Required R packages
install.packages(c("readxl", "readr", "data.table", "ggplot2", "dplyr", "stringr"))
## Data Loading and Initial Exploration

### Installing Required Libraries

```r
# Install libraries
library(readxl)
library(readr)
library(data.table)
library(ggplot2)
library(readr)
library(dplyr)
library(stringr)

##**DATA LOADING**
### **Load transaction data**
df_trans <- read_excel("QVI_transaction_data.xlsx")
### **Load purchasing data**
df_purc <- readr(QVI_purchasing_data.csv)

##**Key Findings**
###**Data Quality Summary**
 - Total Records: 264,836 transactions
 - No Missing Values: Complete data across all 8 columns
 - Unique Products: 114 distinct product SKUs
 - Date Range: July 2018 through June 2019
 - Store Coverage: 272 store locations

##**Data Integrity**
- No null values present in any column
- All product names have descriptive labels with weights
- Date range covers approximately one year of transactions
- Store numbers range from 1-272
