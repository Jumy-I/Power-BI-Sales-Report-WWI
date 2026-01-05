
# Power BI Sales Report – Wide World Importers
<img width="1920" height="1033" alt="Image" src="https://github.com/user-attachments/assets/a6982c22-6788-4393-a94f-da1469a93ee2" />

# Overview

This project is an interactive Sales Report dashboard built in Power BI using the Wide World Importers (WWI) dataset, a Microsoft sample dataset commonly used for analytics and business intelligence training.

The dashboard was created as part of my first Power BI course on DataCamp, with a focus on data loading, data modeling, and building foundational business visuals.

## Objectives

Load data from multiple file formats into Power BI

Build relationships between fact and dimension tables

Create basic measures and visuals to analyze sales performance

Design a simple, readable sales dashboard

## Dataset

The project uses the Wide World Importers (WWI) dataset.

## Data Sources

FactSales – CSV file

Date Dimension (DimDate) – CSV file

Employee Data (DimEmployee) – Excel workbook

This demonstrates the ability to work with multiple data source types within a single Power BI model.

## Data Model

The dashboard follows a basic star schema design:

Tables

Fact Table: FactSales

Dimension Tables:

DimDate

DimEmployee

## Relationships

FactSales[Invoice Date Key] → DimDate[Date]

FactSales[Salesperson Key] → DimEmployee[Employee Key]

These relationships enable time-based analysis and employee-level filtering.

## Dashboard Features

KPI Card: Total Profit

Trend Analysis: Quantity Sold by Year

Interactive Slicer: Salesperson (Employee)

Detail Table: Employee-level sales, quantities, and total sales including tax

The dashboard provides a high-level overview of sales performance with the ability to drill into employee-level details.

## Key Skills Demonstrated

Power BI data ingestion (CSV and Excel)

Data modeling and relationship creation

Basic DAX aggregations

Interactive dashboard design

Business-oriented data visualization

## Notes

This project represents an early-stage Power BI learning milestone.
Future projects will build on this foundation with:

More advanced DAX measures

Improved visual hierarchy and layout

Deeper analytical insights
