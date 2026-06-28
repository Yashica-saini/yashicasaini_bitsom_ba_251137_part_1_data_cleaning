# Cleaning Log

## 1. List of Issues Found

* 20 exact duplicate rows were found.
* 12 duplicate order IDs (24 rows) with conflicting information were identified.
* 26 records had missing region values.
* 21 records had missing ship mode values.
* 18 records had missing discount values.
* 31 records contained invalid discount values.
* 266 records contained date-related issues.
* 80 records had ship dates earlier than order dates.
* Customer names, regions, segments, ship modes, and other text fields had inconsistent capitalization and spacing.

## 2. Cleaning Actions Performed

* Removed exact duplicate rows.
* Standardized text fields using TRIM, Find & Replace, and proper capitalization.
* Replaced missing region values with **Unknown**.
* Replaced missing ship mode values with **Unknown**.
* Treated valid missing discount values as **0**.
* Flagged invalid discount values.
* Created calculated columns:

  * cleaned_discount
  * calculated_sales
  * calculated_profit
  * profit_margin
  * shipping_delay_days
  * order_month
  * order_year
  * data_quality_flag
* Identified duplicate order IDs and flagged conflicting records for review.
* Created a data quality report and pivot summary report.

## 3. Business Rules Applied

* Missing region values were filled with **Unknown**.
* Missing ship mode values were filled with **Unknown**.
* Missing discount values were treated as **0** when other sales fields were valid.
* Negative discounts and discounts above the allowed range were flagged as invalid.
* Cancelled orders were excluded from completed sales summaries.
* Failed payments were excluded from completed sales summaries.
* Refunded orders were identified for separate reporting.
* Records with ship dates earlier than order dates were flagged as invalid shipping records.

## 4. Assumptions Made

* Missing discounts were assumed to be **0** only when other sales-related fields were valid.
* Duplicate order IDs with conflicting information were retained and flagged instead of deleted.
* Existing sales and profit values were preserved for comparison with calculated values.

## 5. Records Removed

* Exact duplicate rows removed: **20**

## 6. Records Flagged

* Duplicate order ID rows flagged for review: **24**
* Invalid discount records: **31**
* Date issue records: **266**
* Ship-before-order records: **80**
* Invalid records in data_quality_flag: **96**

## 7. Limitations

* Some date values remained in mixed text formats and could not be fully standardized automatically.
* Some calculated sales and profit values differed from the original dataset and were reported for review instead of being overwritten.
* Duplicate order IDs required manual review because business information differed between records.
