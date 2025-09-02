# Crop Production Trends Analysis

A comprehensive analysis of global crop production data using Power BI. This project transforms raw, fragmented datasets into a clean, unified, and interactive dashboard that provides insights into production trends, regional contributions, and top-performing crops.

<img width="878" height="497" alt="image" src="https://github.com/user-attachments/assets/59a9ff79-866b-407a-939e-a34cd6abf829" />
)

## Table of Contents

- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [ETL Process (Power Query)](#etl-process-power-query)
- [Data Modeling (Star Schema)](#data-modeling-star-schema)
- [Key Insights & Visualizations](#key-insights--visualizations)
- [License](#license)
- [Contact](#contact)

## Project Overview

The project involved a full end-to-end business intelligence workflow, from data cleaning and transformation to modeling and visualization. The final Power BI dashboard allows users to dynamically explore crop production data, identify key trends, and compare performance across different regions and time periods.

## Data Sources

The analysis is based on several CSV files, which were provided as regional datasets and reference tables.

- **Regional Production Datasets**:
  - `Production_Crops_E_Africa.csv`
  - `Production_Crops_E_Americas.csv`
  - `Production_Crops_E_Asia.csv`
  - `Production_Crops_E_Oceania.csv`

- **Reference Tables**:
  - `elements.csv`
  - `flags.csv`
  - `items.csv`
  - `units.csv`

## ETL Process (Power Query)

The data was prepared using Power Query to ensure data quality and a structured format for analysis. The following steps were executed:

1. **Load Data**: All regional production datasets were loaded into Power Query.
2. **Remove Duplicates**: Duplicate records were identified and removed from each regional dataset to ensure data integrity.
3. **Handle Missing Values**: Missing or invalid values (e.g., M, blank cells, -) in the yearly production columns were replaced with 0 or handled appropriately to facilitate numeric calculations.
4. **Unpivot Columns**: The wide-format yearly data (e.g., Y2016, Y2017) was unpivoted to create a long format, with a single Year column and a Value column for the production volume. This transformation is crucial for time-series analysis.
5. **Append Queries**: All regional queries were appended into a single Master Crop Production Table.

## Data Modeling (Star Schema)

A star schema was established in the Power BI data model to optimize performance and simplify analysis.

- **Fact Table**: The Master Crop Production Table serves as the central fact table, containing the core production values.
- **Dimension Tables**: The reference tables (elements, flags, items, units) were designated as dimension tables. Relationships were created between the Master Crop Production Table and each dimension table on their respective key columns (e.g., Item Code to items, Element Code to elements).

## Key Insights & Visualizations

The Power BI dashboard provides a dynamic view of the data through several key visualizations and features:

- **Dashboard KPIs**: Cards displaying total production, total number of crops, and element categories.
- **Top 5 Crop Production by Area**: A bar chart comparing the production volumes of the top 5 crops for the latest available year in each area.
- **Total Production Trends by Area**: A line chart showing the trend of total crop production from 2016 to the latest year, separated by region.
- **Percentage Contribution of Each Crop**: A donut chart showing the percentage contribution of each crop to the total production for a selected area and year.
- **Crop Production Trends Over Time**: A line chart illustrating production trends for selected crops (e.g., maize, rice, wheat).
- **Slicers & Filters**: Interactive slicers for Item, Area, and Year allow users to filter the data and explore specific subsets.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## Contact

- **Name**: [Mridul Krishan Chawla]
- **Email**: [mridulchawla20@gmail.com]
- **LinkedIn**: [https://www.linkedin.com/in/mridul-chawla-8234b9250/]
