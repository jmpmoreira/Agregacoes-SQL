## 2024-05-23 - AWS Athena Performance Optimization
**Learning:** For AWS Athena workloads, the single biggest performance lever is file format. Converting row-oriented CSV/JSON to columnar Parquet/ORC with Snappy compression reduces data scanned by orders of magnitude (often 90%+), directly impacting query speed and cost.
**Action:** When encountering Athena exercises or setups using raw CSVs, immediately implement a CTAS (Create Table As Select) step to materialize the data into Parquet/Snappy before running analytical queries.
