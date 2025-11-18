# 📊 Excel Data Analysis Project: Retail Sales and Student Scores

This repository showcases my proficiency in a wide range of Microsoft Excel functionalities, focusing on data manipulation, conditional reporting, dynamic aggregation using Pivot Tables, and professional data presentation.

The project utilizes two main datasets: a **Retail Sales Dataset** and a **Student Scores Dataset** (from the 'Day 2 Task 2' file).

---

## 🌟 Key Features and Excel Skills Demonstrated

### 1. **Core Excel Functions**

| Function | Purpose in Project | Data Source |
| :--- | :--- | :--- |
| **`SUM`** | Calculating total values, such as the grand total of all retail sales. | Retail Sales & Day 2 Task 2 |
| **`AVERAGE`** | Calculating basic arithmetic means, such as the overall average score for each student. | Day 2 Task 2 |
| **`SUMIF` / `SUMIFS`** | Calculating conditional sums, such as the total sales amount for a specific **Product Category** (e.g., 'Beauty') or a specific **Gender**. | Retail Sales |
| **`AVERAGEIF` / `AVERAGEIFS`** | Calculating conditional averages, such as the average **Total Sales** for customers in the **'Adult'** generation. | Retail Sales |
| **`VLOOKUP`** | Retrieving specific data from a table based on a unique identifier, such as finding the **Total Sales** for a particular **Transaction ID**. | Retail Sales & Transactions |

### 2. **Data Aggregation, Interactivity, and Presentation**

* **Pivot Tables:** Used to aggregate and summarize complex data, showing **Total Sales** broken down by multiple dimensions like **Gender**, **Generations**, and **Product Category**.
* **Pivot Charts:** Created from the Pivot Tables to visualize data trends and comparisons, enhancing readability of the reports.
* **Slicers:** Implemented for creating dynamic, user-friendly dashboards, allowing for instant filtering of Pivot Tables and Charts by categories like **Product Category** or **Gender**.
* **Conditional Formatting:** Applied to highlights data points (e.g., the highest student scores or the lowest sales figures) to draw immediate attention to key performance indicators.
* **General Formatting:** Ensured professional data presentation through consistent number formats, table styling, and clear sheet organization.

---

## 💡 Data Analysis Insights

The analytical work performed using Pivot Tables, Charts, and conditional functions provides the following key insights:

### Retail Sales Insights (Based on Pivot Tables)

1.  **Top Revenue Drivers:** The **Electronics** and **Clothing** categories were found to be the top-performing, confirming where the majority of marketing or inventory focus should be placed.
2.  **Customer Demographics:** Pivot table analysis shows that the **Adult** generation is the most significant purchasing group, demonstrating the highest total sales volume across all product categories.
3.  **Sales Distribution:** By using `SUMIF` and `AVERAGEIF`, it was confirmed that the average purchase size for the **Adult** generation is higher than other groups, validating their importance to the business.
4.  **Dynamic Reporting:** The implementation of **Slicers** allows stakeholders to quickly filter sales data by month, gender, or product category without altering the underlying report structure.

### Student Performance Insights (Based on `Day 2 Task 2.csv`)

1.  **Top Performers:** The `AVERAGE` function was used to identify top-performing students, and **Conditional Formatting** was applied to automatically highlight the highest averages.
2.  **Subject Strengths:** The `MAX` function helped to quickly pinpoint each student's highest subject score, which can be used to inform personalized educational feedback.

### Transactions (Based on Transactions)

1.  **Finding Product category:** The `VLOOKUP` function was used to identify the product category in the **retail_sales_dataset**
   <img width="802" height="326" alt="image" src="https://github.com/user-attachments/assets/986c2521-8a7f-4f46-af19-fa352ad5fb28" />



---

## 📂 Project Structure

The repository contains the CSV exports of the original data and the sheets where analysis was performed.

* `retail_sales_dataset_Master - Jayason.xlsx - retail_sales_dataset.csv`: The main source of retail transaction data.
* `retail_sales_dataset_Master - Jayason.xlsx - Day 2 Task 2.csv`: The student score data where `AVERAGE` and `MAX` (Highest score) were calculated.
* `retail_sales_dataset_Master - Jayason.xlsx - Transactions.csv`: Auxiliary table used for `VLOOKUP` practice.
* `retail_sales_dataset_Master - Jayason.xlsx - Sheet1.csv` & `Sheet2.csv`: Exports showing the structure of the Pivot Tables and their aggregations (sales by **Gender**, **Product Category**, and **Generations**).

---

## 🛠️ Tools

* **Software:** Microsoft Excel (or similar spreadsheet application).

---

## 💡 Data Analysis Insights

The analytical work performed using Pivot Tables, Pivot Charts, and conditional functions provides the following key insights into the data:

### Retail Sales Insights (Based on Pivot Tables and Conditional Functions)

1.  **Top Revenue Drivers:** The **Electronics** and **Clothing** categories were found to be the top-performing, confirming where the majority of marketing or inventory focus should be placed. The analysis used Pivot Tables to calculate the percentage of total sales for each category.
   <img width="762" height="371" alt="image" src="https://github.com/user-attachments/assets/f5bbbdbf-4def-4a0b-ba2b-5114853cdcb2" />

2.  **Customer Demographics:** Pivot table analysis shows that the **Adult** generation is the most significant purchasing group, demonstrating the highest total sales volume across all product categories.
    <img width="712" height="315" alt="image" src="https://github.com/user-attachments/assets/028b4c39-7c0f-4463-be24-705efeb2f50c" />
3.  **Targeted Spending:** By using functions like **`AVERAGEIF`**, it was confirmed that the average purchase size for the **Adult** generation is higher than other groups, validating their importance to the business.
4.  **Dynamic Reporting:** The implementation of **Slicers** allows stakeholders to quickly filter sales data by categories (e.g., month, gender, or product category) for interactive and immediate reporting without needing to modify the Pivot Table settings.
   <img width="747" height="345" alt="image" src="https://github.com/user-attachments/assets/0b74e052-63c6-4a75-9cba-31b6ee41834b" />


### Student Performance Insights (Based on Day 2 Task 2)

1.  **Top Performers:** The **`AVERAGE`** function was used to calculate the overall student performance, and **Conditional Formatting** was applied to automatically highlight the highest averages and top-performing students.
2.  **Subject Strengths:** The **`MAX`** function helped to quickly pinpoint each student's highest subject score, which can be used to inform personalized educational feedback or identify subject strengths across the class.
<img width="612" height="291" alt="image" src="https://github.com/user-attachments/assets/6b5679ee-8212-4eed-8a4a-882869675c2b" />
