## 2024-03-24 - [Athena Table Optimization]
**Learning:** When creating an optimized Parquet table from a CSV table in Athena/S3, if both share the same root prefix, the original table might recursively read the new Parquet files, causing schema mismatch errors.
**Action:** Always segregate raw data into a `raw/` prefix and optimized data into a separate prefix (e.g., `optimized/`) to ensure clean table definitions.
