# Bolt's Journal

## 2025-05-21 - N+1 Insert Pattern
**Learning:** The raw PDO implementation in controllers tends to loop over input arrays and execute individual `INSERT` statements, leading to N+1 performance issues during write operations.
**Action:** Use batch inserts by constructing dynamic SQL with multiple `VALUES` clauses when handling array inputs.

## 2025-05-21 - Optimizing SELECT * Queries
**Learning:** Legacy controllers often use `SELECT *` which fetches unnecessary data, increasing memory usage. However, removing it requires careful verification of view dependencies, which can be done by mocking data and rendering the view in a script with strict error handling (converting warnings to exceptions).
**Action:** When optimizing SQL queries, create a temporary verification script that mocks the new data structure and renders the dependent views to ensure no fields are missing.
