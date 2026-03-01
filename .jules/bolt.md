## 2024-03-01 - [AWS Athena CTAS Optimization]
**Learning:** AWS Athena queries on raw CSVs are expensive and slow because Athena scans the entire file row by row. Querying columnar formats like Parquet is significantly faster and cheaper.
**Action:** Implemented a pattern to use CREATE TABLE AS SELECT (CTAS) to convert raw CSV data into Parquet format with SNAPPY compression before running analytical queries.
