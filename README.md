# Online Retail Sales Analysis | Power BI

An end-to-end business intelligence project using the Online Retail transaction dataset. The project explores sales performance, country-level demand, and customer revenue using data cleaning, DAX measures, and interactive Power BI report pages.

> **Project status:** Documentation and initial dashboard review are complete. A few report issues are listed under. Fix these in Power BI before describing the dashboard as final.

## Business questions

1. How did monthly revenue change during 2011?
2. Which ten countries generated the highest revenue, excluding the United Kingdom?
3. Which ten customers generated the highest revenue?
4. How is product demand distributed across countries, excluding the United Kingdom?

## Tools and skills

- **Power BI Desktop:** report design, visuals, filters, interactions
- **Power Query:** data inspection, type setting, row filtering
- **DAX:** revenue and quantity measures
- **Data analysis:** revenue trends, country comparisons, customer ranking
- **Data storytelling:** translating metrics into business observations

## Dataset

The supplied CSV contains **541,909 transaction rows** and these fields:

`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.

The transaction dates run from **1 December 2010 to 9 December 2011**. The dataset file is intentionally not included in this repository starter pack. Before publishing or redistributing it, confirm the original source and its licence/permission. Add the source name and URL here once verified.

### Data dictionary

| Field | Meaning | Suggested type |
|---|---|---|
| InvoiceNo | Transaction/invoice identifier | Text |
| StockCode | Product identifier | Text |
| Description | Product description | Text |
| Quantity | Number of units on the transaction row | Whole number |
| InvoiceDate | Transaction date and time | Date/Time |
| UnitPrice | Price per unit | Decimal number |
| CustomerID | Customer identifier; may be blank | Whole number or text |
| Country | Customer country | Text |

## Data preparation

The assignment's row-level cleaning rules were applied:

- Keep rows where `Quantity >= 1`.
- Keep rows where `UnitPrice >= 0`.
- Retain zero-unit-price rows because the rule allows `UnitPrice = 0`.
- Do not remove blank `CustomerID` values from the entire dataset. Exclude them only from the customer-ranking analysis.
- Do not remove duplicate rows unless a separate business rule justifies doing so.

### Cleaning results

| Check | Result |
|---|---:|
| Original rows | 541,909 |
| Rows with `Quantity < 1` | 10,624 |
| Rows with `UnitPrice < 0` | 2 |
| Rows removed by the two rules | 10,626 |
| Rows after cleaning | 531,283 |
| Blank CustomerID values after cleaning | 133,359 |
| Blank Description values after cleaning | 592 |
| Exact duplicate rows after cleaning | 5,231 |
| Countries including UK | 38 |
| Countries excluding UK | 37 |

The two exclusion conditions do not overlap in this supplied CSV. The exact duplicate count is reported for transparency; duplicates were **not** removed by the required cleaning rules.

## DAX measures

Use the actual table name in your Power BI model. The examples below assume it is `Online Retail`.

```dax
Total Revenue =
SUMX(
    'Online Retail',
    'Online Retail'[Quantity] * 'Online Retail'[UnitPrice]
)
```

```dax
Total Quantity =
SUM('Online Retail'[Quantity])
```

```dax
Countries Included =
CALCULATE(
    DISTINCTCOUNT('Online Retail'[Country]),
    'Online Retail'[Country] <> "United Kingdom"
)
```

The `Countries Included` measure is intended for a card on the global-demand page. If the page already has a United Kingdom exclusion filter, the measure can simply be `DISTINCTCOUNT('Online Retail'[Country])`.

## Report pages

### Page 1 — Monthly Revenue | 2011
- Visual: line chart
- X-axis: InvoiceDate by month, sorted chronologically
- Y-axis: `Total Revenue`
- Filter: year 2011 only
- Business use: identify monthly revenue peaks and weaker periods.

### Page 2 — Top 10 Countries Performance
- Visual: clustered column chart in the supplied PBIX
- Category: Country
- Values: `Total Revenue` and `Total Quantity`
- Filter: exclude United Kingdom; Top 10 countries by `Total Revenue`
- Business use: compare leading international markets.

**Interpretation caution:** revenue is currency while quantity is units. Plotting both on the same numeric axis can make the comparison visually misleading. Consider separate aligned charts or a combo chart with a secondary axis and clearly labelled units.

### Page 3 — Top 10 Customers Performance
- Visual: horizontal bar chart
- Category: CustomerID
- Value: `Total Revenue`
- Filter: exclude blank CustomerID; Top 10 by `Total Revenue`
- Sort: descending by revenue
- Business use: identify the highest-value customers.

### Page 4 — Global Product Demand
- Required business question: show quantity demanded across countries, excluding the United Kingdom.
- Recommended visual: world map with Country as Location and `Total Quantity` as Size or colour.
- Add a companion table with Country and `Total Quantity`, sorted descending.
- Optional KPI cards: countries included and total quantity sold.
- Do not repeat the monthly revenue or customer charts on this page.

## Verified reference results from the supplied CSV

All values below were recalculated from the uploaded CSV using the cleaning rules above. Revenue is calculated as `Quantity * UnitPrice`.

### Q1 — Monthly revenue in 2011

| Month | Revenue |
|---|---:|
| January | 691,364.56 |
| February | 523,631.89 |
| March | 717,639.36 |
| April | 537,808.62 |
| May | 770,536.02 |
| June | 761,739.90 |
| July | 719,221.19 |
| August | 759,138.38 |
| September | 1,058,590.17 |
| October | 1,154,979.30 |
| November | 1,509,496.33 |
| December | 638,792.68 |

### Q2 — Top 10 countries by revenue, excluding UK

| Country | Revenue | Quantity |
|---|---:|---:|
| Netherlands | 285,446.34 | 200,937 |
| EIRE | 283,453.96 | 147,447 |
| Germany | 228,867.14 | 119,263 |
| France | 209,715.11 | 112,104 |
| Australia | 138,521.31 | 84,209 |
| Spain | 61,577.11 | 27,951 |
| Switzerland | 57,089.90 | 30,630 |
| Belgium | 41,196.34 | 23,237 |
| Sweden | 38,378.33 | 36,083 |
| Japan | 37,416.37 | 26,016 |

### Q3 — Top 10 customers by revenue

| CustomerID | Revenue |
|---:|---:|
| 14646 | 280,206.02 |
| 18102 | 259,657.30 |
| 17450 | 194,550.79 |
| 16446 | 168,472.50 |
| 14911 | 143,825.06 |
| 12415 | 124,914.53 |
| 14156 | 117,379.63 |
| 17511 | 91,062.38 |
| 16029 | 81,024.84 |
| 12346 | 77,183.60 |

### Q4 — Global demand by country, excluding UK

- Countries included: **37**
- Total quantity sold: **927,162 units**
- Total revenue outside the UK (context only): **1,641,462.46**


## Validation findings and next steps

A review of the supplied PBIX, PDF export, video, and CSV found the following items to fix before publishing final screenshots:

1. **Page 4 country-count card:** the PBIX currently uses `MIN(Country)` while labelling the card as countries included. Replace it with a distinct-count measure.
2. **Page 4 layout:** it repeats a monthly revenue chart, a top-country chart, and a customer chart. Replace these with a map, a complete 37-country quantity table, and relevant KPI cards.
3. **Page 4 interactions:** the screen recording shows selections changing the map and KPI cards. Clear selections before exporting screenshots. Review Edit interactions if unrelated visuals should not filter the map/cards.
4. **Page 1 monthly revenue:** the PDF chart labels do not match the monthly revenue recalculated from the supplied CSV. For example, the CSV gives January 2011 revenue of 691,364.56. Check the measure definition, visual/page/report filters, and interactions, then validate all 12 months against the Q1 table above.
5. **Page 3 Top 10 customers:** the customer IDs visible in the supplied PDF do not match the top 10 recalculated from the supplied CSV. Reapply the Top N filter using `Total Revenue`, exclude blank CustomerID, and sort descending. Validate against the Q3 table above.
6. **Page 2 scale:** revenue and units are different measures with different units. Make the chart's encoding clear or use separate aligned visuals.

These are validation findings, not claims that the PBIX has already been repaired.
```

## How to use

1. Download the dataset from its verified original source and place it locally.
2. Open the `.pbix` file in Power BI Desktop.
3. If the CSV path has changed, use **Transform data → Data source settings** to point Power BI to the local CSV.
4. Apply the cleaning rules and check the DAX measures.
5. Fix the validation items above.
6. Export clean screenshots of all four report pages and add them to `screenshots/`.
7. Save the final `.pbix` in `powerbi/`.

## Key business observations

- The Netherlands is the largest non-UK market by quantity, with 200,937 units.
- EIRE, Germany, and France are also major markets by quantity.
- November 2011 is the highest-revenue month in the recalculated 2011 results.
- Customer 14646 is the highest-revenue customer in the recalculated results.



This is an educational portfolio project. The analysis is based on the supplied transaction dataset and does not represent the financial position or official analysis of a real company.
