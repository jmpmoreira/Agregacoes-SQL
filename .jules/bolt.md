## 2026-02-27 - [Jupyter Notebook Optimization]
**Learning:** Manual manipulation of JSON files (like Jupyter Notebooks) via text patches is error-prone (e.g., missing commas). Always use a proper JSON parser (`json` library in Python) to load, modify, and dump the file structure to guarantee syntax validity.
**Action:** When modifying `.ipynb` files, script the change using Python's `json` module instead of attempting `sed`, `awk`, or manual text insertions.
