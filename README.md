# Zomato Restaurant Data Analysis | Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python.

The main objective is to clean, organize, analyze, and visualize restaurant-related data to understand customer preferences, restaurant ratings, online ordering trends, table booking availability, and restaurant costs.

The project uses Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn to perform data analysis and create meaningful visualizations.

## Objectives

- Understand and explore the restaurant dataset.
- Clean and prepare the data for analysis.
- Convert restaurant ratings into a numerical format.
- Identify missing values and duplicate records.
- Analyze restaurant types and customer votes.
- Compare online and offline ordering ratings.
- Understand table booking availability.
- Analyze restaurant ratings and approximate costs.
- Represent findings using different visualizations.

## Technologies Used

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization

## Dataset Information

The project uses a restaurant dataset containing 148 records and 7 columns.

### Dataset Columns

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Type or category of restaurant |

## Project Workflow

### 1. Importing Libraries
Imported the required Python libraries:
- Pandas
- NumPy
- Matplotlib
- Seaborn

### 2. Loading the Dataset
Loaded the restaurant dataset using Pandas and explored its structure using:
- `head()`
- `shape`
- `info()`
- `describe()`

### 3. Data Cleaning and Preparation

Performed the following data-cleaning operations:

- Converted restaurant ratings into numerical values.
- Standardized column names into lowercase.
- Renamed the approximate cost column.
- Checked missing values.
- Checked duplicate records.

### 4. Exploratory Data Analysis

The following analysis questions were explored:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. What type of restaurant do the majority of customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which ordering mode (online or offline) gets better ratings?
10. Which restaurant types have more offline-ordering records?

## Visualizations

The project uses different visualization techniques:

- Pie Chart – Table booking availability.
- Bar Chart – Top five restaurants based on votes.
- Scatter Plot – Relationship between ratings and votes.
- Count Plot – Restaurant type distribution.
- Histogram – Restaurant rating distribution.
- Box Plot – Comparison of online ordering and ratings.

## Project Structure

```text
Zomato-Restaurant-Data-Analysis/
│
├── Data_Cleaning.ipynb
├── Resturant_data.csv
└── README.md
```

## How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/Zomato-Restaurant-Data-Analysis.git
```

**Step 2:** Open the project folder.

```bash
cd Zomato-Restaurant-Data-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Data_Cleaning.ipynb` and run the cells.

Make sure the CSV dataset is available in the same folder as the notebook.

## Key Learning Outcomes

- Practical experience with Python for data analysis.
- Understanding of data cleaning and preprocessing.
- Working with Pandas DataFrames.
- Performing exploratory data analysis.
- Creating data visualizations.
- Understanding restaurant and customer-related data.

## Author

**Payal Vikas Patil**

MCA Student | Aspiring Data Analyst

---

⭐ If you find this project useful, feel free to explore the repository!
