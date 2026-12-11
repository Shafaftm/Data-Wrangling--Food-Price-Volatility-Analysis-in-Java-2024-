# Data Wrangling: Food Commodity Prices, Rainfall, and Inflation in Java (2024)

A data wrangling project focused on integrating, cleaning, transforming, and exploring data from multiple sources to prepare an analysis-ready dataset of food commodity prices, rainfall, and inflation across Java, Indonesia, in 2024.

## 1. Project Overview

Data from different institutions often have inconsistent structures, formats, and levels of aggregation. These differences create challenges when combining datasets for statistical analysis.

This project focuses on integrating three major datasets:

- **Rainfall Data:** Obtained from the Meteorology, Climatology, and Geophysics Agency (BMKG).
- **Inflation Data:** Obtained from Statistics Indonesia (BPS).
- **Food Commodity Price Data:** Obtained from the Center for Strategic Food Price Information (PIHPS).

Using Python, the datasets were processed through data integration, cleaning, standardization, transformation, and exploratory data analysis (EDA) to produce a structured dataset for further statistical analysis.

## 2. Project Objectives

- Integrate rainfall, inflation, and food commodity price datasets from multiple sources.
- Identify and address data quality issues, including missing values, inconsistent formats, and invalid data.
- Standardize variable names, date formats, and data types.
- Transform datasets into consistent structures for integration.
- Explore the distributions and relationships among rainfall, inflation, and food commodity prices.
- Prepare a clean and structured dataset for further statistical modeling.

## 3. Skills Demonstrated

- Data Collection and Integration
- Data Cleaning and Preprocessing
- Data Transformation
- Data Standardization
- Data Aggregation
- Data Reshaping (Wide-to-Long and Long-to-Wide)
- Handling Missing and Invalid Values
- Data Type Conversion
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Outlier Detection
- Correlation Analysis
- Data Visualization
- Data Pipeline Development

## 4. Data Sources & Overview

The project combines data from three official data sources.

| Data Source | Institution | Data Description |
|---|---|---|
| Rainfall | BMKG | Daily rainfall observations |
| Inflation | BPS | Monthly inflation for the Food, Beverages, and Tobacco expenditure subgroup |
| Commodity Prices | PIHPS | Daily prices of essential food commodities |

### Geographical Coverage

The analysis focuses on six provinces in Java:

1. Banten
2. DKI Jakarta
3. West Java
4. Central Java
5. Special Region of Yogyakarta
6. East Java

### Food Commodities

The analysis covers 11 essential food commodities:

- Shallots
- Garlic
- Rice
- Red Chili
- Cayenne Pepper
- Chicken Meat
- Beef
- Granulated Sugar
- Cooking Oil
- Chicken Eggs

## 5. Data Wrangling Workflow

The data wrangling process was divided into several stages to ensure consistency and compatibility across datasets.

### 5.1 Rainfall Data Processing (BMKG)

The original BMKG data consisted of separate monthly Excel files containing daily rainfall observations for each province.

The processing steps included:

1. Combining 12 monthly files into one annual dataset for each province.
2. Extracting relevant columns, particularly observation dates and rainfall values.
3. Removing irrelevant header rows.
4. Replacing invalid sensor codes such as `8888`, `9999`, and `-` with missing values.
5. Converting date and rainfall variables into appropriate data types.
6. Removing records with invalid dates or missing rainfall values.
7. Aggregating daily rainfall observations into monthly averages for each province.
8. Combining the processed provincial datasets into one consolidated dataset.

### 5.2 Inflation Data Processing (BPS)

The BPS datasets were provided in separate CSV files with inconsistent structures across provinces.

The processing steps included:

1. Automatically identifying header positions in CSV files.
2. Extracting the relevant inflation subgroup: Food, Beverages, and Tobacco.
3. Identifying valid monthly records.
4. Standardizing province names and month labels.
5. Removing irrelevant rows and missing month entries.
6. Renaming variables into a consistent structure: `Province`, `Month`, and `Inflation`.
7. Converting inflation values into numeric data types.
8. Combining the processed provincial datasets into one consolidated dataset.

### 5.3 Food Commodity Price Processing (PIHPS)

The original PIHPS files contained separate Excel files for each commodity, with dates arranged horizontally in a wide-format structure.

The processing steps included:

1. Combining commodity files through automated file processing.
2. Extracting commodity names from file names.
3. Removing irrelevant columns and summary rows, including records labeled "All Provinces".
4. Filtering the dataset to retain only the six provinces in Java.
5. Reshaping the dataset from wide format into long format using `melt()`.
6. Converting date variables into datetime format.
7. Standardizing month names and commodity labels.
8. Cleaning placeholder values and standardizing price fields.
9. Combining all processed commodity datasets.
10. Transforming the long-format dataset into a wide-format structure using `pivot_table()`.

### 5.4 Dataset Integration

After processing the three individual datasets, the next step was to combine them into one integrated dataset.

The integration process involved:

1. Standardizing month labels across all datasets.
2. Aligning province and month identifiers.
3. Merging rainfall and inflation datasets using `Province` and `Month`.
4. Merging the resulting dataset with commodity price data using the same identifiers.
5. Sorting records and saving the integrated dataset in CSV format.

The resulting dataset provides a consistent structure for further statistical analysis and visualization.

## 6. Data Cleaning & Quality Checks

Several data quality issues were identified and addressed throughout the wrangling process.

| Data Quality Issue | Handling Method |
|---|---|
| Inconsistent file structures | Automated header detection and data extraction |
| Invalid rainfall sensor codes | Replaced with missing values |
| Missing and irrelevant rows | Filtering and missing-value handling |
| Inconsistent month labels | Month name standardization |
| Inconsistent date formats | Datetime conversion |
| Non-numeric price values | Text cleaning and numeric conversion |
| Wide-format commodity data | Reshaping using `melt()` |
| Inconsistent column structures | Column renaming and standardization |
| Different data aggregation levels | Monthly aggregation |

These procedures helped establish a consistent data structure before integration and exploratory analysis.

## 7. Exploratory Data Analysis (EDA)

After data integration and cleaning, exploratory data analysis was conducted to understand the characteristics and relationships among the variables.

The analysis included the following stages:

### 7.1 Descriptive Statistics

Descriptive statistics were calculated to examine the distribution of rainfall, inflation, and commodity prices.

Key observations included:

- Average rainfall was approximately 9.38 mm.
- Average inflation was approximately 0.14%.
- Garlic had an average price of approximately Rp42,688.
- Rice had an average price of approximately Rp14,799.
- Red chili, cayenne pepper, and shallots showed relatively high price variability.

### 7.2 Missing Value and Duplicate Detection

Missing values and duplicate records were examined using:

- `isna().sum()`
- `duplicated().sum()`

The reported integrated analysis dataset contained no missing values or duplicate records after the cleaning process.

### 7.3 Outlier Detection

The Interquartile Range (IQR) method was used to identify potential outliers in rainfall, inflation, and commodity price variables.

The analysis identified potential outliers in:

- Shallots: 1 observation
- Garlic: 2 observations
- Chicken eggs: 5 observations

These extreme observations were not automatically removed because they could represent actual market fluctuations or seasonal price movements.

### 7.4 Correlation Analysis

A correlation matrix was calculated to explore linear relationships among rainfall, inflation, and food commodity prices.

Selected findings included:

| Variable Relationship | Correlation |
|---|---:|
| Rainfall and Inflation | 0.458 |
| Rainfall and Red Chili Price | 0.382 |
| Rainfall and Chicken Meat Price | 0.340 |
| Rainfall and Rice Price | 0.248 |
| Shallot and Garlic Prices | 0.603 |
| Chicken Egg and Chicken Meat Prices | 0.719 |

The results indicate varying degrees of linear association among the analyzed variables.

### 7.5 Data Visualization

Several visualization techniques were used to support exploratory analysis:

- **Boxplots:** Examined the distribution and potential outliers of rainfall, inflation, and commodity prices.
- **Correlation Heatmap:** Visualized the strength and direction of relationships among numerical variables.
- **Scatter Plots:** Explored potential relationships between rainfall, inflation, and individual commodity prices.
- **Distribution Plots:** Examined the distributions of rainfall and inflation.

## 8. Key Findings

The exploratory analysis produced several preliminary findings:

1. **Rainfall Variability:** Rainfall showed considerable variation across observation periods and provinces.
2. **Commodity Price Volatility:** Horticultural commodities, particularly chili and shallots, exhibited relatively high price variability.
3. **Rainfall and Inflation:** Rainfall and inflation showed a moderate positive linear correlation of approximately 0.458.
4. **Commodity Relationships:** Some commodity prices showed relatively strong positive correlations, including chicken eggs and chicken meat.
5. **Inflation and Commodity Prices:** Inflation showed relatively weak linear correlations with most individual commodity prices.

These findings represent exploratory associations and do not establish causal relationships.

## 9. Challenges & Solutions

Several challenges were encountered during the data wrangling process.

| Challenge | Solution |
|---|---|
| Multiple files for each province and month | Automated file processing and concatenation |
| Inconsistent BPS CSV structures | Dynamic header detection |
| Different month naming conventions | Standardized month mapping |
| PIHPS wide-format structure | Used `melt()` and `pivot_table()` |
| Invalid and non-numeric values | Data cleaning and type conversion |
| Different data structures across sources | Standardized variables and integrated datasets |

## 10. Tools & Technologies

| Tool / Library | Application |
|---|---|
| Python | Data wrangling and analysis |
| Pandas | Data manipulation, cleaning, aggregation, and integration |
| NumPy | Numerical data processing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| OpenPyXL | Reading and processing Excel files |
| Google Colab | Python development environment |

## 11. Project Outcome

The project successfully transformed multiple raw datasets from BMKG, BPS, and PIHPS into a structured and integrated dataset suitable for further analysis.

The final workflow demonstrates how automated data processing can address inconsistent file structures, different aggregation levels, and data quality issues across multiple sources.

The resulting dataset can support subsequent statistical modeling, including multiple regression analysis, to further investigate the relationships between rainfall, inflation, and food commodity prices.

## 12. Individual Contribution

This project was conducted collaboratively as part of a group assignment.

My individual contributions included:

- Cleaning and integrating BPS inflation data for West Java, East Java, Special Region of Yogyakarta, and Banten.
- Standardizing inflation variables and preparing the processed data for integration.
- Conducting Exploratory Data Analysis (EDA), including descriptive statistics, data quality checks, outlier detection, correlation analysis, and data visualization.

## 13. Project Contents

The repository contains the following project deliverables:

- `README.md` — Project documentation.
- `notebooks` — Python notebooks for data cleaning, integration, and EDA.
- `data/` — Processed datasets and data documentation.
- `Laporan Project` — Final project report in PDF format.

---

**Project Category:** Data Analytics & Data Wrangling  
**Programming Language:** Python  
**Libraries:** Pandas, NumPy, Matplotlib, Seaborn, OpenPyXL  
**Data Sources:** BMKG, BPS, and PIHPS  
**Geographical Coverage:** Six Provinces in Java, Indonesia  
**Analysis Period:** January–December 2024  
**Project Type:** Collaborative Academic Project

*Note: This project focuses on data wrangling and exploratory analysis. The reported correlations are descriptive and should not be interpreted as evidence of causal effects.*
