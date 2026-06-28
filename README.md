# Business Data Cleaning and Reporting Project

## Problem Summary

The objective of this project was to clean, validate, and prepare a retail order dataset for business analysis. The raw dataset contained missing values, duplicate records, inconsistent text formatting, invalid discounts, mixed date formats, and conflicting duplicate order IDs. The cleaned dataset was used to generate quality reports and business pivot summaries.

---

# Dataset Description

The dataset contains retail order information, including:

* Order ID
* Order Date
* Ship Date
* Customer ID
* Customer Name
* Customer Segment
* Region
* State
* City
* Category
* Sub-category
* Product Name
* Ship Mode
* Quantity
* Unit Price
* Discount
* Sales
* Cost
* Profit
* Payment Status
* Order Status

Original records: **932**

Final cleaned records: **912**

---

# Tools Used

* Microsoft Excel
* Pivot Tables
* Excel Functions:

  * TRIM
  * PROPER
  * SUBSTITUTE
  * IF
  * IFERROR
  * COUNTIF
  * TEXT
  * ROUND
  * RIGHT

---

# Cleaning Steps Performed

* Removed exact duplicate rows.
* Standardized customer names using proper capitalization.
* Removed extra spaces from text fields.
* Standardized region, segment, ship mode, category, and sub-category values.
* Filled missing region values with **Unknown**.
* Filled missing ship mode values with **Unknown**.
* Treated valid missing discount values as **0**.
* Flagged invalid discount values.
* Validated order and ship dates.
* Flagged records where ship date occurred before order date.
* Created calculated columns:

  * cleaned_discount
  * calculated_sales
  * calculated_profit
  * profit_margin
  * shipping_delay_days
  * order_month
  * order_year
  * data_quality_flag

---

# Business Rules Applied

* Missing region values were replaced with **Unknown**.
* Missing ship mode values were replaced with **Unknown**.
* Missing discounts were treated as **0** when other sales fields were valid.
* Negative discounts were flagged as invalid.
* Discounts above the allowed range were flagged as invalid.
* Cancelled orders were excluded from completed sales summaries.
* Failed payments were excluded from completed sales summaries.
* Refunded orders were summarized separately.
* Records with ship dates earlier than order dates were flagged as invalid shipping records.

---

# Summary of Data Quality Issues Found

| Issue                                | Count |
| ------------------------------------ | ----: |
| Exact Duplicate Rows                 |    20 |
| Duplicate Order IDs                  |    12 |
| Rows Involved in Duplicate Order IDs |    24 |
| Missing Region Values                |    26 |
| Missing Ship Mode Values             |    21 |
| Missing Discount Values              |    18 |
| Invalid Discounts                    |    31 |
| Date Errors                          |   266 |
| Ship Before Order Records            |    80 |
| Sales Calculation Mismatches         |    73 |
| Profit Calculation Mismatches        |    84 |
| Invalid Records Flagged              |    96 |

---

# Summary of Final Pivot Reports

The following pivot reports were created:

1. Sales and Profit by Region
2. Sales and Profit by Category and Sub-category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded, Cancelled, and Failed Orders by Region
6. Monthly Sales Trend

Two pivot tables were sorted to improve readability and analysis.

---

# Key Business Insights

* The dataset contained 20 exact duplicate records that were removed.
* Twelve duplicate order IDs required manual review because they contained conflicting business information.
* Missing values were successfully standardized using business rules.
* Invalid discount values and shipping date issues were identified and flagged.
* Regional and category-wise sales summaries provide a clear view of business performance.
* Customer segment analysis highlights differences in average profit margins across segments.

---

# Assumptions and Limitations

## Assumptions

* Missing discounts were treated as zero only when all other sales-related fields were valid.
* Duplicate order IDs with conflicting information were retained and flagged instead of deleted.
* Existing sales and profit values were preserved for comparison with calculated values.

## Limitations

* Some mixed-format date values could not be fully standardized automatically.
* Some calculated sales and profit values differed from the original dataset and were reported rather than overwritten.
* Conflicting duplicate order IDs require manual business review.

---

# Screenshots Included

The repository includes the following screenshots:

* `raw_data_preview.png` — Raw dataset before cleaning.
* `cleaned_data_preview.png` — Cleaned dataset with calculated columns.
* `pivot_summary_1.png` — Sales and Profit by Region pivot table.
* `pivot_summary_2.png` — Sales and Profit by Category and Sub-category pivot table.
