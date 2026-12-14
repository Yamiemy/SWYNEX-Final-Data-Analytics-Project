# Automotive Sales Analytics Case Study

## 1. Executive summary
This project examines an automotive model sales dataset to understand overall sales performance, product-line contribution, leading products, geographic concentration, order status and monthly movement. The cleaned dataset contains **2,747 order-line records**, **298 unique orders** and **21 columns**. Recorded sales value totals **$9,760,221.71**, across **96,428 units**.

## 2. Problem statement
Management needs a clear view of sales performance: how much value is recorded, which product lines and products contribute most, where sales are concentrated, how sales move over time, and whether any notable peaks or drops require investigation. The analysis is descriptive; it does not establish causal drivers or profitability because cost and margin fields are not included.

## 3. Dataset information
- **Source file:** `Auto Sales data.csv` (source copy), with a prepared raw-with-issues version and clean version included in `data/`.
- **Rows / columns after cleaning:** 2,747 / 21.
- **Date coverage:** 2018-01-06 to 2020-05-31.
- **Key fields:** `ORDERDATE`, `SALES`, `QUANTITYORDERED`, `PRODUCTLINE`, `PRODUCTCODE`, `COUNTRY`, `STATUS`, `DEALSIZE`, `ORDERNUMBER`.
- **Grain:** one order line per row; `ORDERNUMBER` repeats across line items.
- **Privacy preparation:** customer names, phone numbers, street addresses, contact names and postal codes were excluded from the shareable project data. Analysis-relevant product, date, order, city and country fields are retained.
- **Caveat:** no product description/name, cost, margin or marketing-spend columns are available.

## 4. Data cleaning and quality checks
The supplied raw-with-issues file contained **2,750 rows**; the clean file contains **2,747 rows**. The recorded cleaning actions are:

| Issue | Rows affected | Treatment |
|---|---:|---|
| Exact duplicate records | 3 | Removed using duplicate-row detection. |
| Blank `PRICEEACH` | 2 | Calculated as `SALES / QUANTITYORDERED`, rounded to 2 decimals. |
| Mixed `ORDERDATE` formats | 2 | Parsed supported date formats and standardized to `YYYY-MM-DD`. |
| Inconsistent `PRODUCTLINE` text | 3 | Trimmed whitespace and standardized category capitalization. |

Post-cleaning checks: no exact duplicate rows remain; no missing values remain in the clean file; `ORDERDATE` is parsed as a date in the analysis; numeric measures are treated as numeric. The detailed log is in `data/Auto_Sales_Change_Log.csv`.

## 5. Analysis and results

### Overall performance
- Recorded sales value: **$9,760,221.71**.
- Unique orders: **298**.
- Units ordered: **96,428**.
- Average sales per order line: **$3,553.05**.
- Average order-line sales are not the same as average order value because orders can contain multiple lines.

### Product-line performance
The highest-contributing product line is **Classic Cars** with **$3,842,868.54** (39.4% of recorded sales). The lowest is **Trains** with **$226,243.47** (2.3%).

### Top products
The top product code by recorded sales is **S18_3232** at **$284,249.02**, followed by **S10_1949** ($179,815.23) and **S12_1108** ($168,585.32). Product codes are shown because the dataset does not contain readable product names.

### Time trend
The highest-sales month is **2019-11** at **$1,058,699.29**; the lowest is **2018-01** at **$129,753.60**. Annual totals are:

| Year | Recorded sales |
|---|---:|
| 2018 | $3,353,014.06 |
| 2019 | $4,669,924.56 |
| 2020 | $1,737,283.09 |

2019 recorded sales were **39.3%** higher than 2018. 2020 ends in May in this dataset, so its annual total is partial and should not be compared directly with full years. November 2019 was the largest monthly peak; it was **91.5%** above October 2019, followed by a **64.8%** decrease in December. This is a descriptive fluctuation, not proof of a cause.

### Geography and order status
The highest-sales country is **USA** ($3,355,575.69). Sales by status should be reviewed before revenue recognition: the dataset includes non-shipped statuses. Shipped order lines account for **$9,019,093.94** in recorded sales, while cancelled, on-hold and disputed statuses are also present.

## 6. Dashboard
Open `dashboard.html` in a browser. It contains KPI cards and interactive charts for monthly sales, product-line sales, top products and order status. Separate chart HTML files are available under `charts/`.

## 7. Key business insights
1. **Classic Cars dominate the mix.** Its recorded sales contribution is materially larger than other product lines; protect availability and review its model-level mix.
2. **Sales are concentrated in a small set of product codes.** Prioritize stock and service-level monitoring for the leading products, while checking whether concentration creates supply risk.
3. **November shows a recurring high-sales period.** Compare promotion calendars, order timing and fulfillment capacity around October–December before planning seasonal inventory.
4. **USA is the largest country by recorded sales.** Use it as a priority market for customer and product-line analysis, while checking the geographic mix for growth opportunities.
5. **Order status changes the interpretation of the headline total.** Finance should define whether cancelled, on-hold and disputed sales belong in reported revenue; publish shipped-only and all-status views separately.

## 8. Recommendations
- Build an inventory and replenishment review around top-selling product codes and the Classic Cars category.
- Prepare seasonal capacity and inventory plans ahead of the October–November peak, then monitor December conversion and fulfillment.
- Add product names, cost, gross margin, discounts and customer-segment data to future reporting so management can evaluate profitability and not just sales value.
- Establish a consistent sales KPI definition with order-status inclusion rules and validate monthly results against the finance system.

## 9. Limitations
This is a small descriptive case study using historical order-line data through May 2020. Recorded `SALES` includes multiple order statuses. The dataset does not provide product names, cost, profit, discount, inventory, or campaign variables, so the analysis cannot explain causes or assess profitability. The source's two ambiguous dates were normalized according to the known mixed-format cleaning workflow; retain the change log for auditability.

## 10. Reproducibility
Run `python src/analyze_sales.py` from the project root after installing packages listed in `requirements.txt`. The script rebuilds summary CSVs and chart outputs from the included clean dataset.
