# Bolt's Journal

## 2025-05-21 - N+1 Insert Pattern
**Learning:** The raw PDO implementation in controllers tends to loop over input arrays and execute individual `INSERT` statements, leading to N+1 performance issues during write operations.
**Action:** Use batch inserts by constructing dynamic SQL with multiple `VALUES` clauses when handling array inputs.

## 2025-05-21 - Explicit Column Selection
**Learning:** The application frequently uses `SELECT *` even when only a subset of columns is needed, causing unnecessary data transfer and memory usage (especially with text-heavy columns like addresses).
**Action:** explicitly select only the required columns in SQL queries, especially for list views.
