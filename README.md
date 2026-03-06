# Hospital Patient & Billing Data Analysis

This project demonstrates a data cleaning and transformation pipeline using **Python** and **Pandas**. It processes raw hospital records and billing data to produce a consolidated, analysis-ready dataset.

## 📁 Project Structure

* `BASIC STATISTICS-2.ipynb`: The main Jupyter Notebook containing the data processing logic.
* `Patient_Data.csv`: Raw patient demographics and department assignments.
* `Billing_Data.csv`: Financial records including insurance coverage and final amounts.

## 🚀 Key Features

The pipeline performs the following data engineering tasks:
1.  **Data Loading & Inspection**: Loading multiple CSV sources and checking schema integrity.
2.  **Feature Selection**: Filtering relevant columns for billing analysis and dropping administrative metadata.
3.  **Aggregation**: Calculating total revenue per hospital department using `groupby`.
4.  **Data Cleaning**: 
    * Removing duplicate patient records.
    * Imputing missing `BillAmount` values using the mean of the dataset.
5.  **Data Merging**: Performing an inner join between patient and billing records.
6.  **Dataset Expansion**: 
    * **Row-wise concatenation**: Adding new patient entries.
    * **Column-wise concatenation**: Calculating and adding new metrics like `FinalAmount` (post-discount).

## 🛠️ Requirements

To run the notebook, you will need:
* Python 3.x
* Pandas

```bash
pip install pandas
