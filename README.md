# NextGenLakehouse — Video Demos & Code

Companion repository for the **[NextGenLakehouse YouTube channel](https://www.youtube.com/@nextgenlakehouse)** and **[nextgenlakehouse.com](https://nextgenlakehouse.com/)** — Databricks notebooks, SQL scripts, `.dbc` archives, and Python examples you can import and run directly in your workspace.

---

## Contents

| Demo | File / Folder | Topic |
|---|---|---|
| **Tag Propagation & ABAC** | [`Tag Propagation.py`](./Tag%20Propagation.py) | Automatic Unity Catalog governed tag propagation across CTAS/downstream tables with ABAC column masking. |
| **Unity Catalog Secrets** | [`Unity Catalog Secrets — Demo & Script.ipynb`](./Unity%20Catalog%20Secrets%20%E2%80%94%20Demo%20%26%20Script.ipynb) | End-to-end walkthrough of Unity Catalog secrets as 3-level securable objects (`catalog.schema.secret_name`). |
| **Multi-Statement Transactions (MTT)** | [`Getting started with MTT.sql`](./Getting%20started%20with%20MTT.sql) | Catalog-managed Delta tables with `BEGIN ... END`, `BEGIN ATOMIC`, and `BEGIN TRANSACTION` / `COMMIT` / `ROLLBACK`. |
| **Python Unit Testing Notebook** | [`databricks-unit-testing-demo/`](./databricks-unit-testing-demo/) | Full Databricks notebook walkthrough of Python unit testing (`pytest`, mocking, PySpark DataFrame assertions). |
| **Delta Sharing (Airlines)** | [`delta-sharing-airlines-demo/`](./delta-sharing-airlines-demo/) | Importable `.dbc` end-to-end Delta Sharing demo (provider, receiver, Databricks-to-Databricks & REST API) with airline data. |
| **Python Unit Testing on Databricks** | [`python-unit-tests-demo/`](./python-unit-tests-demo/) | Hands-on `pytest` demo (`pricing.py` + `test_pricing.py`) with a deliberate boundary bug to fix during live walkthroughs. |
| **Databricks ABAC** | [`Getting Started with Databricks ABAC`](./Getting%20Started%20with%20Databricks%20ABAC) | Unity Catalog Attribute-Based Access Control: row filters, column masks, tags, `TO`/`EXCEPT` groups, and Iceberg tables. |
| **SQL Scripting** | [`Getting Started with SQL Scripting.dbc`](./Getting%20Started%20with%20SQL%20Scripting.dbc) | Importable Databricks archive covering SQL variables, blocks, and control flow. |
| **Databricks SQL Collation** | [`Getting started with collation in databricks sql.sql`](./Getting%20started%20with%20collation%20in%20databricks%20sql.sql) | Case-insensitive and locale-aware comparisons, joins, and ordering (`UTF8_LCASE`, `UNICODE_CI_AI`, `UNICODE_RTRIM`). |
| **Recursive CTEs** | [`Getting started with recursive CTE.sql`](./Getting%20started%20with%20recursive%20CTE.sql) | `WITH RECURSIVE` patterns in Databricks SQL: org hierarchies, stepwise formula evaluation, and sessionization. |

---

## Demo Details

### Tag Propagation (`Tag Propagation.py`)
Demonstrates tagging a sensitive column once at the source table and watching both the governed tag and its ABAC column-masking policy automatically propagate into downstream CTAS tables without re-tagging.
- **Prerequisites:** Serverless compute or DBR 19+ with the Tag Propagation preview enabled.

### Unity Catalog Secrets (`Unity Catalog Secrets — Demo & Script.ipynb`)
Walkthrough of creating, granting (`CREATE SECRET`, `READ SECRET`, `WRITE SECRET`, `REFERENCE SECRET`), and consuming Unity Catalog secrets across workspaces with automatic notebook output redaction.

### Multi-Statement Transactions (`Getting started with MTT.sql`)
Compares non-atomic blocks (`BEGIN ... END`), atomic blocks (`BEGIN ATOMIC ... END`), and explicit multi-statement transactions (`BEGIN TRANSACTION`) on catalog-managed tables (`'delta.feature.catalogManaged' = 'supported'`).

### Python Unit Testing (`python-unit-tests-demo/`)
Small pricing module (`pricing.py`) paired with `pytest` tests (`test_pricing.py`). Run locally or in a Databricks workspace with:
```bash
pytest python-unit-tests-demo/
```

### Getting Started with Databricks ABAC (`Getting Started with Databricks ABAC`)
Row-level filtering (`CREATE POLICY ... ROW FILTER`), PII column masking (`CREATE POLICY ... COLUMN MASK`), conditional masks, and group exceptions (`TO` / `EXCEPT`). Adjust the catalog/schema (`dkushari_uc`, `fgac_abac`) and managed storage paths to match your workspace.

### Getting Started with SQL Scripting (`Getting Started with SQL Scripting.dbc`)
Import via **Workspace → Import → File** in Databricks to expand the full notebook set.

### Databricks SQL Collation (`Getting started with collation in databricks sql.sql`)
Covers collation literals, schema/table defaults, `ALTER COLUMN ... COLLATE`, string functions (`contains`, `startswith`, `endswith`, `replace`), and locale-aware `ORDER BY`. Update the catalog/schema placeholder before running.

### Recursive CTEs (`Getting started with recursive CTE.sql`)
Three ready-to-run `WITH RECURSIVE` examples: employee-manager path traversal, arithmetic formula parsing, and 5-minute sliding/fixed-window sessionization.

### Python Unit Testing Notebook (`databricks-unit-testing-demo/`)
Comprehensive Databricks notebook (`python_unit_testing_demo.py`) demonstrating `pytest`, fixtures, mocking, and PySpark DataFrame testing patterns directly inside Databricks. See [`databricks-unit-testing-demo/README.md`](./databricks-unit-testing-demo/README.md).

### Delta Sharing Airlines Demo (`delta-sharing-airlines-demo/`)
End-to-end Delta Sharing `.dbc` archive covering Provider setup, External Receiver consumption, Databricks-to-Databricks sharing, and the Delta Sharing REST API using airline flight datasets. See [`delta-sharing-airlines-demo/README.md`](./delta-sharing-airlines-demo/README.md).

---

## How to Use

1. **Notebooks & SQL files (`.py`, `.sql`, `.ipynb`):** Clone this repository with Databricks Git Folders or import individual files via **Workspace → Import**.
2. **`.dbc` archives:** Upload via **Workspace → Import → File**.
3. Update placeholder catalog/schema names to match your Unity Catalog environment.

---

*More tutorials, guides, and newsletters at [nextgenlakehouse.com](https://nextgenlakehouse.com/) and [YouTube @nextgenlakehouse](https://www.youtube.com/@nextgenlakehouse).*
