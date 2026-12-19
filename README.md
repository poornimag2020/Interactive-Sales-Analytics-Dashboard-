# 🛒 Retail Sales Data Analysis and Visualization Using Python

## 📌 Project Overview

This project focuses on analyzing retail sales data using Python and data visualization techniques. The main objective is to understand sales performance, customer behavior, product performance, payment methods, order status, and monthly sales trends.

The project uses **Pandas** for data manipulation and **Matplotlib** for creating different visualizations.

Various charts such as Bar Charts, Pie Charts, Line Charts, Histograms, Scatter Plots, and Box Plots are used to explore the dataset and identify useful business insights.

---

## 🎯 Project Objectives

- To analyze retail sales data.
- To understand customer purchasing behavior.
- To identify the best-performing product categories.
- To analyze different payment methods.
- To understand monthly sales trends.
- To analyze customer age distribution.
- To identify the top 10 cities based on sales.
- To understand the relationship between discounts and sales.
- To analyze order status distribution.
- To identify the top 10 products based on sales.
- To visualize sales distribution and identify potential outliers.

---

## 📂 Dataset Information

**Dataset Name:** `clean_final_data.matplotlib.csv`

**Dataset Dimensions:**

- Total Rows: 49,222
- Total Columns: 17

### Dataset Columns and Descriptions

| Column Name | Description |
|:---|:---|
| OrderID | Unique identification number of each order |
| CustomerID | Unique identification number of each customer |
| OrderDate | Date on which the order was placed |
| ProductID | Unique identification number of each product |
| Quantity | Number of products purchased |
| Discount | Discount applied to the order |
| PaymentMethod | Payment method used by the customer |
| Status | Current order status |
| Age | Age of the customer |
| City | Customer's city |
| SignupDate | Customer registration date |
| CustomerSegment | Customer category or segment |
| ProductName | Name of the purchased product |
| Category | Product category |
| UnitPrice | Price of one product unit |
| Sales | Total sales amount |
| OrderValue | Total value of the order |

### 🎯 Important Output Columns

The following columns are important for sales analysis:

- **Sales:** Used to calculate total sales and analyze sales performance.
- **Category:** Used to compare sales across product categories.
- **PaymentMethod:** Used to understand customer payment preferences.
- **OrderDate:** Used to analyze monthly sales trends.
- **Age:** Used to understand customer age distribution.
- **City:** Used to identify cities with the highest sales.
- **Discount:** Used to analyze the relationship between discounts and sales.
- **Status:** Used to analyze order completion and other order statuses.
- **ProductName:** Used to identify the best-selling products.

---

## 🛠️ Technologies and Libraries Used

| Technology | Purpose |
|:---|:---|
| Python | Programming language |
| Pandas | Data loading, cleaning, and manipulation |
| Matplotlib | Data visualization |
| Jupyter Notebook | Writing and executing Python code |

---

# 🔄 Project Workflow

## Step 1: Import Required Libraries

Import the required Python libraries for data analysis and visualization.

```python
import pandas as pd
import matplotlib.pyplot as plt
```

**Explanation:**

- `pandas` is used for data manipulation and analysis.
- `matplotlib.pyplot` is used to create different types of charts and graphs.

## Step 2: Load the Dataset

Read the CSV dataset using Pandas.

```python
df = pd.read_csv("clean_final_data.matplotlib.csv")

print(df.head())
```

**Output:**

```text
   OrderID  CustomerID   OrderDate  ProductID  Quantity  Discount
0   500001      103695  2025-08-28       2003       4.0      10.0
1   500002      107935  2024-05-31       2014       1.0      10.0
2   500003      105141  2025-08-10       2002       1.0      20.0
3   500004      108780  2024-10-11       2012       1.0      10.0
4   500005      101187  2024-02-19       2008       2.0       0.0
```

The dataset is successfully loaded into a Pandas DataFrame.

## Step 3: Check Dataset Information

Use the `info()` method to understand the dataset structure.

```python
print(df.info())
```

**Output:**

```text
<class 'pandas.DataFrame'>
RangeIndex: 49222 entries, 0 to 49221
Data columns (total 17 columns):
 #   Column           Non-Null Count  Dtype
---  ------           --------------  -----
 0   OrderID          49222 non-null  int64
 1   CustomerID       49222 non-null  int64
 2   OrderDate        49222 non-null  str
 3   ProductID        49222 non-null  int64
 4   Quantity         49222 non-null  float64
 5   Discount         49222 non-null  float64
 6   PaymentMethod    49222 non-null  str
 7   Status           49222 non-null  str
 8   Age              49222 non-null  float64
 9   City             49222 non-null  str
 10  SignupDate       49222 non-null  str
 11  CustomerSegment  49222 non-null  str
 12  ProductName      49222 non-null  str
 13  Category         49222 non-null  str
 14  UnitPrice        49222 non-null  float64
 15  Sales            49222 non-null  float64
 16  OrderValue       49222 non-null  float64

dtypes: float64(6), int64(3), str(8)
memory usage: 9.6 MB
```

**Explanation:**

- `RangeIndex` represents the total number of records.
- `Non-Null Count` represents the number of non-missing values.
- `Dtype` represents the data type of each column.
- `memory usage` represents the memory occupied by the DataFrame.

**Result:** The dataset contains 49,222 records and 17 columns, with no missing values reported in the initial DataFrame.

---

# 📊 Data Visualization

## Step 4: Bar Chart – Sales by Category

A Bar Chart is used to compare total sales across different product categories.

### Python Code

```python
category_sales = df.groupby("Category")["Sales"].sum()

plt.figure(figsize=(10, 5))

plt.bar(category_sales.index, category_sales.values)

plt.title("Sales by Category")
plt.xlabel("Category")
plt.ylabel("Total Sales")

plt.xticks(rotation=45)

plt.show()
```

### Output

**Sales by Category – Bar Chart**

The chart displays the total sales generated by each product category.

**Insight:** This visualization helps identify which product categories contribute more to overall sales.

---

## Step 5: Pie Chart – Payment Method Distribution

A Pie Chart is used to understand the distribution of different payment methods.

### Python Code

```python
payment = df["PaymentMethod"].value_counts()

plt.figure(figsize=(7, 7))

plt.pie(
    payment.values,
    labels=payment.index,
    autopct="%1.1f%%",
    startangle=90
)

plt.title("Payment Method Distribution")

plt.show()
```

### Output

**Payment Method Distribution – Pie Chart**

The chart displays the percentage distribution of different payment methods.

**Insight:** This visualization helps understand customer payment preferences and identify the most frequently used payment methods.

---

## Step 6: Line Chart – Monthly Sales Trend

A Line Chart is used to analyze changes in sales over different months.

### Python Code

```python
df["OrderDate"] = pd.to_datetime(df["OrderDate"])

monthly_sales = df.groupby(
    df["OrderDate"].dt.to_period("M")
)["Sales"].sum()

plt.figure(figsize=(12, 5))

plt.plot(
    monthly_sales.index.astype(str),
    monthly_sales.values,
    marker="o"
)

plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Total Sales")

plt.xticks(rotation=90)

plt.grid()

plt.show()
```

### Output

**Monthly Sales Trend – Line Chart**

The chart represents the monthly sales performance over time.

**Insight:** This visualization helps identify sales growth, declining sales periods, and monthly fluctuations.

---

## Step 7: Histogram – Customer Age Distribution

A Histogram is used to understand the distribution of customer ages.

### Python Code

```python
plt.figure(figsize=(8, 5))

plt.hist(
    df["Age"].dropna(),
    bins=15,
    edgecolor="black"
)

plt.title("Customer Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")

plt.show()
```

### Output

**Customer Age Distribution – Histogram**

The histogram displays how customers are distributed across different age groups.

**Insight:** This visualization helps identify the age groups that are most represented in the customer dataset.

---

## Step 8: Horizontal Bar Chart – Top 10 Cities by Sales

A Horizontal Bar Chart is used to identify the top 10 cities based on total sales.

### Python Code

```python
city_sales = df.groupby("City")["Sales"].sum()

top_cities = city_sales.sort_values(
    ascending=False
).head(10)

plt.figure(figsize=(10, 6))

plt.barh(
    top_cities.index,
    top_cities.values
)

plt.title("Top 10 Cities by Sales")
plt.xlabel("Total Sales")
plt.ylabel("City")

plt.gca().invert_yaxis()

plt.show()
```

### Output

**Top 10 Cities by Sales – Horizontal Bar Chart**

The chart displays the 10 cities generating the highest total sales.

**Insight:** This visualization helps identify the strongest sales-performing geographical locations.

---

## Step 9: Scatter Plot – Discount vs Sales

A Scatter Plot is used to visualize the relationship between discounts and sales.

### Python Code

```python
plt.figure(figsize=(8, 5))

plt.scatter(
    df["Discount"],
    df["Sales"],
    alpha=0.5
)

plt.title("Discount vs Sales")
plt.xlabel("Discount")
plt.ylabel("Sales")

plt.show()
```

### Output

**Discount vs Sales – Scatter Plot**

Each point represents an observation showing the relationship between the discount and sales amount.

**Insight:** This visualization helps examine whether sales values change with different discount levels.

---

## Step 10: Bar Chart – Order Status Distribution

A Bar Chart is used to analyze the distribution of different order statuses.

### Python Code

```python
status = df["Status"].value_counts()

plt.figure(figsize=(8, 5))

plt.bar(
    status.index,
    status.values
)

plt.title("Order Status Distribution")
plt.xlabel("Order Status")
plt.ylabel("Number of Orders")

plt.xticks(rotation=45)

plt.show()
```

### Output

**Order Status Distribution – Bar Chart**

The chart displays the number of orders belonging to each order status.

**Insight:** This visualization helps understand the distribution of completed and other order statuses.

---

## Step 11: Box Plot – Sales Distribution

A Box Plot is used to understand the distribution of sales values and identify potential outliers.

### Python Code

```python
plt.figure(figsize=(8, 5))

plt.boxplot(df["Sales"].dropna())

plt.title("Sales Distribution")
plt.ylabel("Sales")

plt.show()
```

### Output

**Sales Distribution – Box Plot**

The Box Plot displays the median, quartiles, spread, and potential outliers in the sales data.

**Insight:** This visualization helps understand sales variability and identify unusually high or low sales values.

---

## Step 12: Bar Chart – Top 10 Products by Sales

A Bar Chart is used to identify the top 10 products based on total sales.

### Python Code

```python
product_sales = df.groupby("ProductName")["Sales"].sum()

top_products = product_sales.sort_values(
    ascending=False
).head(10)

plt.figure(figsize=(10, 6))

plt.bar(
    top_products.index,
    top_products.values
)

plt.title("Top 10 Products by Sales")
plt.xlabel("Product Name")
plt.ylabel("Total Sales")

plt.xticks(rotation=45, ha="right")

plt.tight_layout()

plt.show()
```

### Output

**Top 10 Products by Sales – Bar Chart**

The chart displays the 10 products generating the highest total sales.

**Insight:** This visualization helps identify popular and high-revenue-generating products.

---

# 📈 Project Analysis and Key Insights

The project includes nine different visualizations to understand the retail sales dataset.

| Visualization | Purpose |
|:---|:---|
| Bar Chart – Sales by Category | Compare sales across product categories |
| Pie Chart – Payment Methods | Understand payment preferences |
| Line Chart – Monthly Sales | Analyze monthly sales trends |
| Histogram – Customer Age | Understand customer age distribution |
| Horizontal Bar Chart – Top Cities | Identify high-performing cities |
| Scatter Plot – Discount vs Sales | Examine discount and sales relationships |
| Bar Chart – Order Status | Analyze order status distribution |
| Box Plot – Sales | Identify sales distribution and potential outliers |
| Bar Chart – Top Products | Identify high-selling products |

---

## 📌 Key Learnings

- Loading datasets using Pandas.
- Understanding dataset structure using `info()` and `head()`.
- Working with numerical and categorical columns.
- Grouping data using `groupby()`.
- Calculating total sales using `sum()`.
- Counting categorical values using `value_counts()`.
- Sorting data using `sort_values()`.
- Selecting the top 10 records using `head(10)`.
- Converting date columns using `pd.to_datetime()`.
- Extracting monthly information using `.dt.to_period("M")`.
- Creating Bar Charts, Pie Charts, Line Charts, and Histograms.
- Understanding customer behavior and product performance.
- Identifying potential outliers using Box Plots.

---

# 🚀 Conclusion

This project demonstrates the use of Python for Retail Sales Data Analysis and Visualization.

Using Pandas and Matplotlib, the dataset was analyzed through different visualization techniques to understand product performance, customer behavior, payment methods, geographical sales distribution, and monthly sales trends.

The project provides practical experience in data loading, data manipulation, grouping, aggregation, and visualization.

These insights can help businesses understand their sales performance and make better data-driven decisions.

---

## 👩‍💻 Author

**Poornima G**

*Aspiring Data Scientist | Data Analytics | Machine Learning Enthusiast*

- **GitHub:** [Poornima G](https://github.com/poornimag2020)
- **LinkedIn:** [Poornima G](https://www.linkedin.com/in/poornima-g-/)

---

## 🏷️ Skills & Technologies

`Python` `Pandas` `Matplotlib` `Data Analysis` `Data Visualization` `Exploratory Data Analysis` `Retail Sales Analysis` `Data Manipulation` `Jupyter Notebook`

---

⭐ **If you find this project interesting, feel free to explore the repository!**
