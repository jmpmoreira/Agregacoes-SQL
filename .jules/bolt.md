## 2024-05-22 - [Athena Recursive Read Pitfall]
**Learning:** AWS Athena/Presto external tables pointing to an S3 root or prefix recursively read *all* files. If you generate optimized data (e.g., Parquet) into a subfolder of the raw table's location, the raw table will fail to read the new format.
**Action:** Always structure data lakes with distinct prefixes for raw data (e.g., `s3://bucket/raw/`) and optimized data (e.g., `s3://bucket/optimized/`) to prevent schema collisions and infinite recursion.
