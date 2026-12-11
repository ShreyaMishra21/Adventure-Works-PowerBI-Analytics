# Adventure Works Sales, Product & Customer Analytics (Power BI)

An interactive multi-page Power BI report analyzing Adventure Works sales, product profitability, return rates, and customer demographics using a star-schema data model, custom DAX measures, bookmarks, drill-through, and Field Parameters.

---

## Report Pages & Visual Previews

### 1. Home Page
![Home Page](Home.png)

* Custom landing page with navigation buttons to jump directly to Key Findings or any analytical report page.

### 2. Key Findings (Bookmarks)
![Key Findings](Bookmark.png)

* Pre-configured bookmark views highlighting key business segments (*Default Category View*, *Bikes Category Data*, *Customers with Bikes Purchase*, and *Female Customers*).

### 3. Category Analysis
![Category Analysis](Category.png)
* **Category KPIs & Return Rates:** Evaluates category-level Revenue (`$24.91M`), Sold Quantity (`84.17K`), Return Quantity (`1.828K`), Return Rate (`2.17%`), Total Orders (`25.16K`), Bulk Orders (`OrderQuantity > 1`), and Average Revenue (`$444.54`).
* **Highest Return Identification:** Highlights the subcategory (**Shorts**) and product (**Road-650 Red, 52**) with the highest return rates.
* **Order Patterns:** Compares **Weekday vs. Weekend** order volume and **Total Orders % by Category** across *Accessories*, *Bikes*, and *Clothing*, with interactive slicers for *Country*, *Years*, *Gender*, and *Months*.

### 4. Product Analysis
![Product Analysis](Product.png)
* **Product Profitability & Cost Metrics:** Tracks Total Cost (`$14.46M`), Total Profit (`$10.46M`), and Average Retail Price (`$714.44`), highlighting **Water Bottle - 30 oz.** as the most ordered product and **Mountain-200 Black, 46** as the most profitable product.
* **Weekly Trends & Latest-Month Target Gauge:** Visualizes **Total Profit per Week** and **Total Returns per Week** using calculated week-start dates, alongside a KPI gauge tracking latest-month actual orders (`2.15K`) against the `+10%` target (`2.38K` via `Prev_Month_Orders * 1.1`).
* **Geographic Distribution:** Maps **Total Orders per Country** with a custom report-page tooltip.

### 5. Category Tooltip
![Category Tooltip](Tooltip.png)

* Custom hover tooltip embedded in the *Product Analysis* geo-map to display the category order breakdown (*Accessories*, *Bikes*, *Clothing*) for each country.

### 6. Customer Analysis
![Customer Analysis](Customer.png)
* **Top Customer & Demographic KPIs:** Identifies top revenue-generating customer **Mr. Maurice Shan** (`$12,407.95`), top occupation (**Professional**), and total customer base (`18.15K`).
* **Customer Segmentation:** Displays a customer revenue and order table with conditional data bars, alongside **% Orders by Gender** (pie chart), **% Orders by Income Label** (`Low <= $30,000`, `Average $30,001–$80,000`, `High > $80,000` in a doughnut chart), **Revenue by Age Groups** (treemap), and monthly revenue trends.

### 7. Dynamic X-Axis & Y-Axis
![Dynamic X-Axis & Y-Axis](Explorer.png)

* Self-service exploration page built with Power BI **Field Parameters**, allowing users to dynamically switch both the X-axis (*Years, Months, Country, Gender, Income_Label, Age_Groups, CategoryName*) and Y-axis metrics (*Total_Profit, Bulk_Orders, Revenue, Sold_Qty, Total_Orders, Total_Returns*) on a single chart.


---

## Technical & DAX Implementation
* **Data Modeling:** Star-schema model connecting fact tables (`Sales`, `Returns`) with dimension tables (`Calendar`, `Products`, `Subcategories`, `Categories`, `Customers`, `Territories`), with custom measures organized into dedicated `KPIs` display folders.
* **DAX Measures & Time Intelligence:** Implemented row-level and filter-context calculations using `SUMX`, `RELATED`, `CALCULATE`, `DATEADD`, and `REMOVEFILTERS`.
* **Calculated Columns:** Created custom columns using `WEEKDAY`, `FORMAT`, `DATE`, and nested `IF` statements for `Weekend_or_Weekday`, `Week_Start`, `Month_Start`, and `Income_Level` segmentation.
* **Interactive Report Features:** Built cross-page drill-through (`Category Analysis` → `Customer Analysis`), pre-filtered bookmarks, one-click filter reset buttons, and Field Parameters.


