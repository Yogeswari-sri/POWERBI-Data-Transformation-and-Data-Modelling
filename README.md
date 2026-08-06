# POWERBI-Data-Transformation-and-Data-Modelling
Data Transformation and Modelling Description
A concise, professional description you can paste into your GitHub README to explain the Data Transformation and Modelling work for your E‑Commerce Sales Database project in Excel. It covers goals, inputs, transformation pipeline, modelling decisions, key calculations, validation, and usage notes.

-------------------------------

Overview
Purpose: Prepare, clean, and model raw e‑commerce data so it becomes a reliable, analysis‑ready dataset for reporting and dashboards in Excel and downstream BI tools.
Outcome: A normalized Excel workbook containing structured tables, a documented data model, reusable transformation steps, and a set of validated measures and views for reporting.

-----------------------------------

Data Sources and Ingestion
Sources included

Order system export: Orders.csv with OrderID, CustomerID, OrderDate, OrderStatus, ShippingAddress.

Order line items: OrderDetails.csv with OrderID, ProductID, Quantity, UnitPrice, Discount.

Product catalog: Products.xlsx with ProductID, Name, Category, SupplierID, CostPrice, ListPrice, Stock.

Customer master: Customers.xlsx with CustomerID, Name, Email, Region, SignupDate.

Payments and refunds: Payments.csv with PaymentID, OrderID, Amount, PaymentDate, Method, RefundFlag.

Ingestion notes

Files are imported into Excel as structured Tables (Insert → Table) to preserve schema and enable refreshable queries.
----------------------------------------

Use Power Query (Get & Transform) to connect to CSV/XLSX sources and create repeatable import steps.
Transformation Pipeline
1. Initial cleanup

Remove empty rows and columns; standardize header names to snake_case or PascalCase.

Trim whitespace, normalize text case, and remove non‑printable characters.

2. Type enforcement and parsing

Convert date strings to proper Date types; parse numeric fields and coerce currency columns to Decimal.

Split compound address fields into Street, City, State, PostalCode when available.

3. Deduplication and key integrity

Deduplicate by natural keys (e.g., OrderID, ProductID).

Validate foreign keys: ensure every OrderDetail.OrderID exists in Orders; log orphan records to an exceptions table.
4. Enrichment

Add derived columns: OrderMonth, OrderQuarter, OrderYear, OrderWeek, IsReturned (from RefundFlag).

Lookup product category and customer region using merge operations.

5. Aggregation and staging

Create staging tables for aggregated views: DailySales, ProductSalesSummary, CustomerLifetimeValue using Group By in Power Query.

6. Output

Load transformed tables back to Excel sheets as Tables and to the Data Model (Power Pivot) for modelling.
<img width="608" height="320" alt="S" src="https://github.com/user-attachments/assets/7ceef8c7-71c0-4451-9c64-a4d8b3001d01" />


The goal of this Data Transformation is to Remove Duplicates and handling missing values to put summarization statistics. Create a summarization table of order date and establish Relationship, Apply  cross-filter .
1. Remove Duplicates
2. Go to Home → Remove Rows → Remove Duplicates.

Select the relevant columns (e.g., Order ID, Customer ID) to ensure uniqueness.

2. Handle Missing Values
Options in Power Query:

Replace Values: Fill missing entries with defaults (e.g., replace null in Quantity with 0).

Remove Rows: Delete rows with critical nulls (e.g., missing Order Date).

Fill Down/Up: Carry forward values in hierarchical datasets.
4. Establish Relationships
Where: In the Model View of Power BI.

Steps:

Drag and drop fields (e.g., OrderDate in Orders table → Date in Calendar table).

Ensure one‑to‑many relationships are correctly set (e.g., one Date → many Orders).
5. Apply Cross‑Filter
Cross Filter Direction:

Found in Manage Relationships → Edit Relationship.
Relationships

FactSales[OrderDate] → Date[Date] (many‑to‑one)

FactSales[CustomerID] → Customers[CustomerID]

FactSales[ProductID] → Products[ProductID]

FactSales[OrderID] → Payments[OrderID] (one‑to‑many)

Design decisions

Use a surrogate key for FactSales to avoid composite key complexity in Excel.

Keep the Date dimension dense and continuous to support time intelligence.

Store monetary values in a consistent currency and precision.

Key Calculations and Measures

Calculated columns (Power Query or DAX)

NetUnitPrice = UnitPrice * (1 - Discount)

LineTotal = Quantity * NetUnitPrice

Measures (Power Pivot DAX examples)

Total Sales

TotalSales
=
𝑆
𝑈
𝑀
(
FactSales[LineTotal]
)
Orders Count

OrdersCount
=
𝐷
𝐼
𝑆
𝑇
𝐼
𝑁
𝐶
𝑇
𝐶
𝑂
𝑈
𝑁
𝑇
(
FactSales[OrderID]
)
Average Order Value

AOV
=
TotalSales
OrdersCount


Options: Single or Both.

Example:

If you want filtering from Calendar to affect Orders, set Single.

If you want filtering to work both ways (e.g., Orders filtering Calendar), set Both.

Best Practice: Use Single unless analysis requires bi‑directional filtering, as “Both” can cause ambiguity.

