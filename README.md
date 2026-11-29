# Crowdfunding ETL Pipeline

An end-to-end **Extract → Transform → Load** pipeline. It takes messy crowdfunding data from Excel workbooks, reshapes it into normalized relational tables, and loads it into a **PostgreSQL** database.

*Built with a partner (L. Sierra) as part of a data analytics program.*

## The Problem
The raw data came as two Excel files: one with campaign details and one with contact information. They had combined fields (e.g., `"music/indie rock"` in one column), embedded JSON-like contact strings, and no keys linking records together. Data in that shape can't be queried reliably.

## What I Built
**Extract**
- Read `crowdfunding.xlsx` and `contacts.xlsx` into pandas DataFrames

**Transform**
- Split combined category/sub-category values into separate fields and generated unique IDs (`cat1`–`cat9`, `subcat1`–`subcat24`)
- Built a clean **campaign** table: renamed columns, converted data types, and converted Unix timestamps to dates
- Parsed contact records two ways, with **pandas** and with **regular expressions**, to extract IDs, split names, and pull out emails
- Exported each table to CSV (`category.csv`, `subcategory.csv`, `campaign.csv`, `contacts.csv`)

**Load**
- Designed the schema and an **ERD in QuickDBD** with primary and foreign keys
- Wrote the PostgreSQL schema (`crowdfunding_db.sql`), created the tables, imported the CSVs, and verified each table with queries

## Database Schema
![ERD](Crowdfunding_ETL_Schema.PNG)

## Tech
Python · pandas · NumPy · regex · PostgreSQL · QuickDBD

## Repo Contents
| File | Purpose |
|---|---|
| `ETL_Mini_Project_Starter_Code_SEly_LSierra.ipynb` | Extract and transform notebook |
| `crowdfunding_db.sql` | PostgreSQL table schema |
| `Resources/` | Raw Excel inputs and cleaned CSV outputs |
| `*_table_sql.png` | Screenshots verifying each loaded table |
