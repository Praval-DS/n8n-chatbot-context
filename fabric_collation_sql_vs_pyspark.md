# Clarification on Workspace Collation vs. Spark Engine Behavior

## Executive Summary

There is a distinct difference in how case sensitivity is handled depending on the compute engine used within the Lakehouse environment. While the workspace may be configured as case-insensitive, this setting primarily governs the **SQL Analytics Endpoint**. The Spark engine (used by Notebooks and Spark Jobs) remains case-sensitive by default, which frequently causes unexpected query results for teams transitioning from SQL Server.

---

## Functional Breakdown

| Feature | Behavior | Engine Used |
|---------|----------|-------------|
| Workspace Collation | Case-Insensitive | T-SQL (SQL Analytics Endpoint) |
| Notebooks / Jobs | Case-Sensitive | Apache Spark (PySpark / Spark SQL) |

---

## 1. The SQL Analytics Endpoint

The case-insensitive collation enabled at the workspace level applies strictly when querying data through the **SQL Analytics Endpoint using T-SQL**. This ensures compatibility for users coming from a traditional SQL Server background.

## 2. The Spark Engine (Notebooks)

By default, the **Spark engine is case-sensitive**. This is why your queries in PySpark and Spark SQL require exact casing to return results. This is inherent to the Spark architecture and is **not overridden** by the Lakehouse workspace settings.

---

## Recommended Solution: The ILIKE Operator

To bridge the gap between the case-insensitive Lakehouse setting and the case-sensitive Spark engine, we recommend using the **ILIKE** operator in your Spark SQL queries.

**Standard SQL in SQL Analytics endpoint:**

```sql
SELECT * FROM table WHERE name = 'digital'
```

This succeeds when name is `Digital` with collation case-insensitive at the workspace level.

**Spark SQL Solution:**

```sql
SELECT * FROM table WHERE name ILIKE 'digital'
```

This will succeed regardless of casing.

---

## When This Matters: Common Scenarios

Understanding this difference is critical in the following situations:

### Scenario 1: Migrating SQL Server Queries to Notebooks

If your team is moving queries from the SQL Analytics Endpoint into PySpark Notebooks for better performance or more complex logic, existing `WHERE` clauses that relied on case-insensitive matching will silently return fewer (or zero) rows. This is the most common source of data discrepancies after migration.

### Scenario 2: Joining Tables with Inconsistent Casing

When joining tables from different source systems, one system may store values as `DIGITAL REALTY` while another stores `Digital Realty`. In the SQL Endpoint, these join successfully. In Spark, they produce no match and result in NULL rows in your output.

### Scenario 3: Filtering on User Input or Lookup Values

If your notebook accepts parameters (e.g., a location name or customer name) and uses them in filters, the casing of the input must exactly match the stored value in Spark. Using `ILIKE` or `.lower()` normalization avoids this problem.

---

## Common Pitfalls

| Pitfall | What Happens | How to Avoid |
|---------|-------------|--------------|
| Assuming workspace collation applies to Spark | Queries return fewer or zero rows | Always use `ILIKE` or normalize casing with `.lower()` in PySpark |
| Using `LIKE` instead of `ILIKE` in Spark SQL | `LIKE` is still case-sensitive in Spark | Use `ILIKE` for case-insensitive pattern matching |
| Joining on string keys without normalizing | Joins silently drop non-matching rows | Apply `.lower()` to both sides of join keys in PySpark, or use `ILIKE` in Spark SQL |
| Testing only in SQL Endpoint, deploying in Notebook | Tests pass but production fails | Always validate queries in the same engine where they will run |
| Column name casing differences | `SELECT Name` works in T-SQL but may fail in Spark if column is `name` | Use exact column names in Spark; reference the schema with `df.printSchema()` |

---

## PySpark Alternative: Using .lower()

If you prefer a PySpark DataFrame approach instead of Spark SQL, normalize values using the `lower()` function:

```python
from pyspark.sql.functions import lower

# Filter with case-insensitive matching
df.filter(lower(df["name"]) == "digital")

# Join with case-insensitive keys
df1.join(df2, lower(df1["company"]) == lower(df2["company"]))
```

---

## Summary

- **SQL Analytics Endpoint**: Case-insensitive (workspace collation applies).
- **Spark Engine (Notebooks)**: Case-sensitive (workspace collation does NOT apply).
- **Best Practice**: Use `ILIKE` in Spark SQL or `.lower()` in PySpark for case-insensitive operations.
- **Always test in the target engine** -- do not assume SQL Endpoint behavior carries over to Notebooks.
