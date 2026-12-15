# Online-Sales-Dashboard
An interactive 4-page Power BI dashboard that analyzes online retail transactions: revenue trends, top countries, top customers and global product demand.
Dashboard overview

Business Problem

The business wants to know:

How does revenue change month by month?
Which countries bring in the most revenue and sales volume?
Which customers contribute the most revenue?
Where in the world is product demand highest?
Dataset
Source: Online Retail data set (Online Retail Data Set.xlsx), transactions from Dec 2010 to Dec 2011
Rows after cleaning: 43,181
Customers: 409 | Countries: 35 | Invoices: 1,870
Column	Meaning
InvoiceNo	Invoice number
StockCode	Product code
Description	Product name
Quantity	Units sold
InvoiceDate	Date and time of the sale
UnitPrice	Price per unit
CustomerID	Customer identifier
Country	Customer's country
Tools Used

Power BI Desktop, Power Query (M), DAX, Excel

Data Cleaning (Power Query)
Loaded the Excel sheet and promoted the first row to headers.
Set correct data types: Quantity and CustomerID as whole numbers, InvoiceDate as date/time, UnitPrice as decimal, Description and Country as text.
Kept only rows with Quantity >= 1, which removes returns and cancellations.
Kept only rows with UnitPrice >= 0, which removes invalid prices.
Excluded United Kingdom and Austria from the analysis.
Removed rows with a missing CustomerID.
Filtered Rows  = Table.SelectRows(..., each [Quantity] >= 1)
Filtered Rows1 = Table.SelectRows(..., each [UnitPrice] >= 0)
Filtered Rows2 = Table.SelectRows(..., each [Country] <> "Austria" and [Country] <> "United Kingdom")
Filtered Rows3 = Table.SelectRows(..., each [CustomerID] <> null and [CustomerID] <> "")
DAX Measures

Total Revenue =
SUMX(
    'Online Retail',
    'Online Retail'[Quantity] * 'Online Retail'[UnitPrice]
)

Multiplies quantity by unit price on every row, then adds them up.
Total Quantity = SUM('Online Retail'[Quantity])
Dashboard Pages
Page	Title	Visuals
1	Monthly Revenue | 2011	Line chart of Total Revenue by Year and Month
2	Top 10 Countries Performance	Clustered column chart: Total Revenue and Total Quantity by Country (Top 10 filter)
3	Top 10 Customers Performance	Bar chart: Total Revenue by CustomerID (Top 10 filter)
4	Global Product Demand	KPI cards (Countries Included, Total Quantity), map sized by quantity, monthly revenue line chart, Top N country and customer charts

Page 1 Page 2 Page 3

Key Insights
Total revenue is about $1.59M from 907K units sold across 35 countries.
Top 5 countries by revenue: Netherlands ($285K), EIRE ($266K), Germany ($229K), France ($209K) and Australia ($139K).
Revenue is concentrated in a few customers. The top 4 customers generate about 42% of revenue, and customer 14646 alone brings in about $280K.
Sales peak in the autumn. October 2011 is the highest month (about $214K), followed by November (about $180K). The December 2011 figure is low because the data ends on 9 Dec.
Assumptions and Limitations
The UK and Austria are excluded, so totals cover the remaining 35 countries only.
Returns and cancellations are removed, so revenue is gross sales, not net.
Rows with no CustomerID are dropped, so guest purchases are not counted.
Non-product rows such as POSTAGE are still included in the data.
