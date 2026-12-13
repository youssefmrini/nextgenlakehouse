# Python Unit Testing in Databricks - Demo

A comprehensive demonstration of how to write and run unit tests inside Databricks notebooks using **pytest** and **ipytest**. This project provides practical, runnable examples covering everything from basic assertions to parameterized tests and data quality validation -- all executed directly within a Databricks notebook environment.

---

## Table of Contents

- [Project Description](#project-description)
- [Prerequisites](#prerequisites)
- [What's Covered](#whats-covered)
- [How to Use](#how-to-use)
- [Best Practices Summary](#best-practices-summary)
- [References](#references)
- [License](#license)

---

## Project Description

Unit testing is a critical part of building reliable data pipelines, yet it is often overlooked in notebook-based development. This demo shows that you can write and execute pytest-style unit tests directly inside a Databricks notebook, making it easy to validate transformation logic, DataFrame operations, and data quality checks without leaving your workspace.

The notebook (`python_unit_testing_demo.py`) is a Databricks-compatible Python source file that can be imported directly into any Databricks workspace. It defines sample helper functions, creates test data, and runs a full suite of pytest tests using ipytest's `%%ipytest` cell magic.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Databricks Workspace** | Any Databricks workspace (AWS, Azure, or GCP). Works with Databricks Community Edition as well. |
| **Cluster Runtime** | Databricks Runtime 12.0+ (or any runtime supporting `%pip install`). |
| **pytest** | Installed automatically by the notebook via `%pip install pytest ipytest`. |
| **ipytest** | Installed automatically by the notebook. Enables running pytest inside notebook cells with the `%%ipytest` magic command. |
| **Python Knowledge** | Basic familiarity with Python and PySpark DataFrames. |

No additional setup is required -- the notebook handles library installation on the fly.

---

## What's Covered

The notebook walks through the following test categories, each with working code and explanations:

### 1. Sample Helper Functions
Defines four reusable functions that serve as the system under test:
- `calculate_total_amount()` -- Aggregates a numeric column using Spark's `sum`.
- `filter_by_threshold()` -- Filters DataFrame rows above a given value.
- `add_derived_column()` -- Creates a new column from the sum of two existing columns.
- `validate_columns_exist()` -- Checks whether required columns are present in a DataFrame.

### 2. Basic Unit Tests
Demonstrates straightforward pytest tests for the helper functions:
- Testing aggregation results (`calculate_total_amount`).
- Testing filter correctness with row counts and value verification.
- Testing edge cases like filters that return empty results.

### 3. Column Operation Tests
Tests for DataFrame schema manipulation and validation:
- Verifying that derived columns are added correctly with expected values.
- Validating column existence checks for both positive and negative cases.

### 4. Parameterized Tests
Uses `@pytest.mark.parametrize` to run the same test logic across multiple input/output combinations:
- Four threshold/expected-count pairs tested in a single test function.
- Demonstrates how to reduce duplication while increasing coverage.

### 5. Testing with Real Databricks Tables
Shows how to write tests against actual catalog tables (e.g., `samples.nyctaxi.trips`):
- Verifying table accessibility and data availability.
- Schema validation against expected column names.
- Graceful handling via `pytest.skip()` when sample tables are unavailable.

### 6. Data Quality Checks
Introduces a `check_data_quality()` function and tests it thoroughly:
- Null count and null percentage calculations.
- Tests with DataFrames that contain null values and DataFrames that do not.
- Validates all returned metrics (total rows, null count, non-null count, null percentage).

### 7. pytest Fixtures
Throughout the notebook, fixtures are used extensively to demonstrate:
- `SparkSession` fixtures for test isolation.
- `sample_df` fixtures that create small, focused test DataFrames.
- `df_with_nulls` fixtures for null-handling scenarios.

---

## How to Use

### Import into Databricks

1. **Clone this repository** into your Databricks workspace:
   - Navigate to **Repos** in the Databricks sidebar.
   - Click **Add Repo** and paste the repository URL.
   - Click **Create Repo**.

2. **Open the notebook**:
   - Navigate to `python_unit_testing_demo` inside the cloned repo.
   - Attach it to a running cluster.

3. **Run the notebook**:
   - Click **Run All** or execute cells individually.
   - The first cell installs `pytest` and `ipytest` via `%pip install`.
   - Subsequent cells define functions, create test data, and run test suites.
   - Test results appear inline after each `%%ipytest` cell.

### Manual Import (Alternative)

1. Download `python_unit_testing_demo.py` from this repository.
2. In Databricks, go to **Workspace** > **Import**.
3. Upload the `.py` file (Databricks will recognize it as a notebook source file).
4. Attach a cluster and run.

### Run Locally with Databricks Connect (Advanced)

If you have [Databricks Connect](https://docs.databricks.com/en/dev-tools/databricks-connect/index.html) configured:

```bash
pip install pytest ipytest databricks-connect
pytest python_unit_testing_demo.py
```

---

## Best Practices Summary

These best practices are detailed in the notebook and summarized here for quick reference:

1. **Use Fixtures** -- Create reusable, single-purpose fixtures for SparkSession and test data. Avoid duplicating setup logic across tests.

2. **Test Isolation** -- Each test should be independent. Do not rely on execution order. Clean up any resources after tests complete.

3. **Test Data** -- Use small, representative datasets created programmatically. Always consider edge cases such as empty DataFrames, null values, and boundary conditions.

4. **Assertions** -- Write descriptive assertion messages. Test both positive (happy path) and negative (error/edge) scenarios. Verify row counts, schemas, and actual data values.

5. **Performance** -- Keep individual unit tests fast (under 5 seconds). Use `.limit()` when testing against large tables. Mock external dependencies where possible.

6. **Organization** -- Group related tests logically. Use clear, descriptive names following the pattern `test_<function_name>_<scenario>`. Consider using test classes for related test groups.

---

## References

- [Unit testing for notebooks](https://docs.databricks.com/aws/en/files/python-unit-tests) -- Official Databricks documentation on writing Python unit tests in notebooks.
- [Test Databricks Connect apps](https://docs.databricks.com/en/dev-tools/databricks-connect/cluster-config.html) -- Running tests locally with Databricks Connect.
- [pytest documentation](https://docs.pytest.org/en/stable/) -- Full reference for the pytest framework.
- [ipytest on PyPI](https://pypi.org/project/ipytest/) -- ipytest library for running pytest inside Jupyter/Databricks notebooks.
- [Software engineering best practices for notebooks](https://docs.databricks.com/en/notebooks/best-practices.html) -- Databricks guidance on structuring notebook code for maintainability.

---

## License

This project is provided as a demo for educational purposes. Feel free to use and adapt the code for your own Databricks projects.
