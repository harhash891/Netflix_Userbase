# Netflix Userbase Analysis

This repository contains an exploratory data analysis (EDA) of a Netflix userbase dataset. The analysis is performed in a Jupyter Notebook (`n1.ipynb`) using Python and popular data science libraries.

## Dataset

The dataset `Netflix Userbase.csv` includes user-level subscription information with the following columns:

- **User ID** – unique identifier  
- **Subscription Type** – plan type (Basic, Standard, Premium)  
- **Monthly Revenue** – monthly subscription fee (USD)  
- **Join Date** – date user joined  
- **Last Payment Date** – date of last payment  
- **Country** – user’s country  
- **Age** – user age  
- **Gender** – Male/Female  
- **Device** – device used (Smartphone, Tablet, Laptop, Smart TV)  
- **Plan Duration** – subscription duration (1 Month only in this dataset)

## Analysis & Visualizations

The notebook performs the following steps:

1. **Data loading & inspection**  
   - Load CSV, check for duplicates and missing values.

2. **Descriptive statistics**  
   - Summary statistics for numerical columns (`User ID`, `Monthly Revenue`, `Age`).

3. **Unique value counts**  
   - Number of unique values per column.

4. **Average monthly revenue by subscription type**  
   - Grouped calculation – Premium has slightly higher average revenue.

5. **User count by country**  
   - Spain and United States have the highest number of users (451 each).

6. **Age by plan duration**  
   - Sum of ages for each plan duration (only "1 Month" present).

7. **Total revenue by gender**  
   - Female users contribute slightly more total revenue.

8. **Average age by device**  
   - Laptop users have the highest average age (~39.0).

9. **Scatter plot: Age vs Monthly Revenue**  
   - Colored by Gender – shows distribution and potential trends.

10. **Boxplots & bar charts**  
    - Distribution of monthly revenue, subscription type counts, device counts, age distribution.

11. **Pairplot**  
    - Relationship between `Monthly Revenue` and `Age` with kernel density estimation.

12. **Bar plot: Average revenue by country**  
    - United Kingdom has the highest average monthly revenue (~12.67).

## Key Findings (Summary)

- **Subscription types**: Basic, Standard, and Premium have similar average monthly revenues (~12.5–12.6 USD).
- **User distribution**: Spain and United States have the most users (451 each).
- **Gender split**: Roughly balanced with slightly higher total revenue from females.
- **Age by device**: Laptop users are slightly older on average than other devices.
- **Revenue by country**: United Kingdom leads in average monthly revenue.
- **Age distribution**: Majority of users between 30–45 years old.
- **Device usage**: Smartphones are the most common device, followed by Laptops and Tablets.
- **Plan duration**: All users have a 1-month plan in this dataset.

## Requirements

The notebook uses the following Python libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

Install dependencies with:

```bash
pip install pandas numpy matplotlib seaborn
