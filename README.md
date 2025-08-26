🔹 Steps of the Project

Data Preparation (Data Warehouse Design)

Created a Data Warehouse schema containing Fact and Dimension tables.

Key tables used:

DimProduct (ProductID, ProductName, ProductCategory)

DimCustomer (CustomerID, CustomerName, CustomerAddress)

DimTime (CalendarYear, CalendarQuarter)

FactSales (Qty, TotalPrice)

Data Source View (DSV)

Defined the relationships between Fact and Dimension tables.

Selected only the required attributes from each dimension to simplify the cubes (e.g., ProductID & ProductName from DimProduct, CalendarYear from DimTime).

Cube Development in SSAS

Product Cube: Displays product quantities over years using Product and Time dimensions.

Prod_Cust Cube: Analyzes the relationship between products, customers, and sales over time. Includes calculated measure Sales Unit Price (Total Price / Qty) and a KPI to ensure sales meet the minimum target (1000 units). Arabic translations were also added for dimensions and measures.

Sales Cube: A comprehensive cube showing all dimensions with measures such as Customer Count, Product Count, Salesman Count, Channel Count, Quantity, Total Price, and Number of Orders.

KPI and Calculations

Implemented a KPI (Qty KPI) with status indicator "Faces" to monitor sales performance against target.

Created calculated measures in MDX (e.g., Sales Unit Price).

Excel Analysis and Reporting

Connected Microsoft Excel 2007 to SSAS cubes.

Built Pivot Tables and Pivot Charts to visualize sales performance, product trends, and KPI comparisons (Qty vs. Target).

Demonstrated how business users can explore data interactively for decision-making.

🎯 Key Outcomes

Gained hands-on experience in Data Warehousing lifecycle: ETL → Cube Design → KPI → Reporting.

Delivered interactive insights into product performance, customer behavior, and sales trends.

Showed the value of combining SSIS + SSAS + Excel for a complete BI solution.
