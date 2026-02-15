## 2025-02-15 - AWS Athena Performance Pattern
**Learning:** Querying CSV files directly in AWS Athena (especially via external tables) is inefficient for analytical queries because it requires scanning the entire file and parsing text.
**Action:** Always prefer converting raw data to columnar formats like Parquet (with Snappy compression) using CTAS (Create Table As Select) before running heavy aggregations. This significantly reduces data scanned and cost.
