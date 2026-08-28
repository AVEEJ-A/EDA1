# 📊 Sales Analysis – Exploratory Data Analysis (EDA)

## 1. Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a Superstore sales dataset using Python.

The objective is to understand sales performance, product categories, customer information, discounts, profit, and delivery time through data analysis and visualization.

The complete analysis was performed using **Google Colab**.

---

## 2. Objectives

The main objectives of this project are:

* Load and inspect the sales dataset.
* Understand the structure and data types.
* Perform descriptive statistical analysis.
* Check for missing values.
* Convert date columns into proper datetime format.
* Create a new `Delivery Days` feature.
* Analyze sales by product category.
* Visualize the sales distribution.
* Identify useful patterns from the dataset.

---

## 3. Technologies Used

* Python 3
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 4. Dataset

The dataset used is a **Superstore Sales Dataset**.

### Dataset Details

| Property                          |                             Value |
| --------------------------------- | --------------------------------: |
| Rows                              |                            10,194 |
| Original Columns                  |                                21 |
| Columns after feature engineering |                                22 |
| Numerical Columns                 | Sales, Quantity, Discount, Profit |
| Date Columns                      |             Order Date, Ship Date |

The original dataset contains 10,194 records and 21 columns.

---

# 5. EDA Implementation

## 5.1 Import Required Libraries

### Code

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### Output

No output is produced because this cell only imports the required libraries.

The same imports are present in the Colab notebook.

---

## 5.2 Load the Dataset

### Code

```python
df = pd.read_csv("/content/samplesuperstore.csv")
```

### Output

The dataset is successfully loaded into the DataFrame `df`.

The notebook uses `samplesuperstore.csv` as the input dataset.

---

## 5.3 Display Dataset Information

### Code

```python
df.info()
```

### Output

```text
RangeIndex: 10194 entries, 0 to 10193
Data columns (total 21 columns):

Row ID          10194 non-null
Order ID        10194 non-null
Order Date      10194 non-null
Ship Date       10194 non-null
Ship Mode       10194 non-null
Customer ID     10194 non-null
Customer Name   10194 non-null
Segment         10194 non-null
Country/Region  10194 non-null
City            10194 non-null
State/Province  10194 non-null
Postal Code     10194 non-null
Region          10194 non-null
Product ID      10194 non-null
Category        10194 non-null
Sub-Category    10194 non-null
Product Name    10194 non-null
Sales           10194 non-null
Quantity        10194 non-null
Discount        10194 non-null
Profit          10194 non-null
```

The dataset initially contains **10,194 rows and 21 columns**.

---

## 5.4 Check Dataset Shape

### Code

```python
df.shape
```

### Output

```text
(10194, 21)
```

This confirms that the dataset contains **10,194 records and 21 columns**.

---

## 5.5 Generate Descriptive Statistics

### Code

```python
df.describe()
```

### Output

```text
             Row ID         Sales      Quantity      Discount        Profit
count  10194.000000  10194.000000  10194.000000  10194.000000  10194.000000
mean    5097.500000    228.225854      3.791838      0.155385     28.673417
std     2942.898656    619.906839      2.228317      0.206249    232.465115
min        1.000000      0.444000      1.000000      0.000000  -6599.978000
25%     2549.250000     17.220000      2.000000      0.000000      1.760800
50%     5097.500000     53.910000      3.000000      0.200000      8.690000
75%     7645.750000    209.500000      5.000000      0.200000     29.297925
max    10194.000000  22638.480000     14.000000      0.800000   8399.976000
```

### Key observations

* Average Sales = **228.23**
* Average Quantity = **3.79**
* Average Discount = **0.155**
* Average Profit = **28.67**
* Minimum Profit = **-6599.978**
* Maximum Profit = **8399.976**
* Maximum Sales = **22638.48**

These values are taken directly from the notebook output.

---

# 6. Data Preprocessing

## 6.1 Convert Order Date

### Code

```python
df['Order Date'] = pd.to_datetime(
    df['Order Date'],
    format='mixed',
    dayfirst=False
)
```

### Output

No direct output is produced.

The `Order Date` column is converted from `object` to `datetime64[ns]`.

---

## 6.2 Convert Ship Date

### Code

```python
df['Ship Date'] = pd.to_datetime(
    df['Ship Date'],
    format='mixed',
    dayfirst=False
)
```

### Output

No direct output is produced.

The `Ship Date` column is converted to `datetime64[ns]`.

---

# 7. Create Delivery Days Feature

### Code

```python
df['Delivery Days'] = (
    df['Ship Date'] - df['Order Date']
).dt.days
```

### Output

A new column called `Delivery Days` is added to the dataset.

Example output:

```text
Order Date   Ship Date    Delivery Days
2023-01-03   2023-01-07       4
2023-01-04   2023-01-08       4
2023-01-04   2023-01-08       4
2023-01-04   2023-01-08       4
2023-01-05   2023-01-12       7
```

The notebook calculates delivery time by subtracting `Order Date` from `Ship Date`.

---

# 8. Display First Five Records

### Code

```python
df.head()
```

### Output

```text
   Row ID        Order ID Order Date  Ship Date
0       1  US-2023-103800 2023-01-03 2023-01-07
1       2  US-2023-112326 2023-01-04 2023-01-08
2       3  US-2023-112326 2023-01-04 2023-01-08
3       4  US-2023-112326 2023-01-04 2023-01-08
4       5  US-2023-141817 2023-01-05 2023-01-12
```

The displayed DataFrame contains **22 columns**, including the newly created `Delivery Days` column.

---

# 9. Find Unique Categories

### Code

```python
df['Category'].unique()
```

### Output

```text
array([
    'Office Supplies',
    'Furniture',
    'Technology'
], dtype=object)
```

The dataset contains three product categories:

1. Office Supplies
2. Furniture
3. Technology

This output is directly present in the Colab notebook.

---

# 10. Check Missing Values

### Code

```python
df.isnull().sum()
```

### Output

```text
Row ID            0
Order ID          0
Order Date        0
Ship Date         0
Ship Mode         0
Customer ID       0
Customer Name     0
Segment           0
Country/Region    0
City              0
State/Province    0
Postal Code       0
Region            0
Product ID        0
Category          0
Sub-Category      0
Product Name      0
Sales             0
Quantity          0
Discount          0
Profit            0
Delivery Days     0
```

### Finding

There are **no missing values** in any of the 22 columns after feature engineering.

---

# 11. Sales by Category

## 11.1 Calculate Category Sales

### Code

```python
category_sales = df.groupby('Category')['Sales'].sum()
```

### Output

The grouped sales values are:

```text
Category
Furniture          754747.7613
Office Supplies    731893.3140
Technology         839893.2790
Name: Sales, dtype: float64
```

---

# 12. Sales by Category Visualization

### Code

```python
category_sales.plot(
    kind='bar',
    figsize=(8,5)
)

plt.title("Sales by Category")
plt.ylabel("Total Sales")
plt.show()
```

### Output

A **bar chart** is generated showing the total sales for:

* Furniture
* Office Supplies
* Technology

The notebook uses this exact visualization code.

### Observation

**Technology** has the highest total sales among the three categories, followed by **Furniture** and **Office Supplies**.

---

# 13. Sales Distribution

### Code

```python
plt.figure(figsize=(8,5))

sns.histplot(
    df['Sales'],
    bins=30
)

plt.title("Sales by Distribution")
plt.show()
```

### Output

A histogram is generated to visualize the distribution of sales values.

The histogram uses **30 bins** and displays how frequently different sales values occur.

---

# 14. EDA Summary

The analysis performed in the Google Colab notebook includes:

| EDA Task                | Result     |
| ----------------------- | ---------- |
| Dataset loading         | Successful |
| Dataset rows            | 10,194     |
| Original columns        | 21         |
| Final columns           | 22         |
| Missing values          | 0          |
| Date conversion         | Completed  |
| Delivery Days           | Created    |
| Categories              | 3          |
| Category sales analysis | Completed  |
| Sales visualization     | Completed  |
| Sales distribution      | Visualized |

---

# 15. Key Findings

### Dataset

The dataset contains **10,194 records and 21 original columns**.

### Data Quality

No missing values were found across the dataset, including the newly created `Delivery Days` column.

### Categories

Three categories are present:

* Office Supplies
* Furniture
* Technology

### Sales

Technology generated the highest category sales:

```text
Technology         839893.2790
Furniture          754747.7613
Office Supplies    731893.3140
```

### Profit

The dataset contains both positive and negative profit values. The minimum recorded profit is **-6599.978**, while the maximum is **8399.976**.

---

# 16. Conclusion

This Exploratory Data Analysis provides an overview of the Superstore sales dataset.

The analysis covers dataset inspection, statistical analysis, data preprocessing, missing-value checking, feature engineering, category-based sales analysis, and visualization.

The results show that **Technology has the highest total sales among the three product categories**, while the dataset contains both profitable and loss-making transactions.

The `Delivery Days` feature also provides an additional measure that can be used for analyzing shipping performance.

---

# 17. Project Files

```text
Sales-Analysis-EDA/
│
├── Sales_Analysis_Colab.ipynb
├── samplesuperstore.csv
└── README.md
```

---

# 18. How to Run

1. Open `Sales_Analysis_Colab.ipynb` using Google Colab.
2. Upload `samplesuperstore.csv`.
3. Make sure the file is available at:

```text
/content/samplesuperstore.csv
```

4. Run the notebook cells from top to bottom.
5. Review the generated outputs and visualizations.

---

# 19. Author

**K. Jeeva Saravanan**

MCA – Computer Science

---

## ⭐ Project Type

**Exploratory Data Analysis (EDA)**

**Dataset:** Superstore Sales Dataset

**Environment:** Google Colab

**Language:** Python
