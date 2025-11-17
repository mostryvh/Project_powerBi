# 📊 Bikes Sales Performance Analysis -- Project Documentation

## 🚀 1. Project Introduction

This project is a full Power BI interactive dashboard developed to
analyze the sales and operational performance of a bike manufacturing
company during the years 2015--2017. The dashboard provides actionable
insights for strategic decision‑making.

### Tools Used

-   **Power BI Desktop**
-   **DAX (Data Analysis Expressions)**
-   **ERP CSV raw files**

------------------------------------------------------------------------

## 🧩 2. Data Model (Star Schema)

A star schema was implemented connecting dimension tables with fact
tables.

  ------------------------------------------------------------------------
  Table              Type               Key Columns
  ------------------ ------------------ ----------------------------------
  Sales Fact         Fact               totalRev, total profit, quantity
                                        sold, OrderDate

  Returns Fact       Fact               quantity return

  Customers Dim      Dimension          AnnualIncome, EducationLevel,
                                        Occupation, MaritalStatus, Gender

  Product Dim        Dimension          ProductName, ModelName,
                                        ProductStyle, Color, Size

  Territories Dim    Dimension          Country, Continent, TerritoryKey

  Calendar Dim       Dimension          Year, Month
  ------------------------------------------------------------------------

------------------------------------------------------------------------
# 📸 Dashboards Screenshots

### 🏠 Home Page
![Home](Pictures/Home.png)

### 📊 Overview Page
![Overview](Pictures/Overview.jpg)

### 👤 Customer Page
![Customer](Pictures/customer.png)

### 📦 Product Page
![Product](Pictures/Prduct.jpg)

### 🗺️ Territories Page
![Territories](Pictures/territories.png)

### 🗂️ Table Relationships / Schema
![Schema](Pictures/skema.jpg)

![Links](Pictures/linke.jpg)



## 📌 3. KPIs & Measures

  KPI                  Definition                          Example
  -------------------- ----------------------------------- ----------
  Total Revenue        SUM of revenue                      \$24.91M
  Total Profit         Revenue -- Cost                     \$10.46M
  Return Rate %        Returns quantity ÷ Sales quantity   2.18%
  Active Territories   Unique active regions               10

------------------------------------------------------------------------

## 📈 4. Dashboard Pages

### 🏠 4.1 Home Page

Executive summary with core KPIs.

### 📊 4.2 Overview Page

-   Monthly sales trends\
-   Profit overview\
-   Sales by continent

### 👤 4.3 Customer Dashboard

Analysis of: - CLV by income\
- Return rate by education\
- Return rate by occupation

### 📦 4.4 Product Dashboard

-   Top‑selling subcategories\
-   Models with highest return rate\
-   Return by product color

### 🗺️ 4.5 Territories Dashboard

-   Revenue & sales by country\
-   Return rate by market\
-   Performance heatmap

------------------------------------------------------------------------

## 🖼️ 5. Project Screenshots

You may insert your screenshots here using:

    ![Description](./image-name.png)

Example:

    ## Home Page
    ![Home Dashboard](images/home.png)

------------------------------------------------------------------------

## 🏁 6. Conclusion

This Power BI project delivers deep insights into sales performance,
customer behavior, product trends, and geographic sales activity ---
enabling data‑driven decision‑making.
