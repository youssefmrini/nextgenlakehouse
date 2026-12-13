# Delta Sharing Airlines Demo

A hands-on demonstration of [Delta Sharing](https://docs.databricks.com/en/delta-sharing/index.html) using real-world airline data. This project walks through the full lifecycle of securely sharing Delta tables across organizations using Databricks Unity Catalog.

---

## What is Delta Sharing?

Delta Sharing is an **open protocol for secure data sharing** across organizations, regardless of the platforms or clouds they use. It allows data providers to share live datasets directly -- without copying data -- so that recipients always see the most up-to-date information.

Key benefits:

- **Open and vendor-agnostic**: Recipients can consume shared data with any compatible client (Databricks, Apache Spark, pandas, etc.).
- **Secure by design**: Providers retain full control over access, auditing, and revocation.
- **No data duplication**: Shared data is read in place; there is no need to copy or move files.
- **Governed through Unity Catalog**: Shares, recipients, and permissions are all managed centrally.

---

## Architecture

The diagram below illustrates the provider-to-recipient flow used in this demo:

```
+---------------------+          +------------------+          +-----------------------+
|   DATA PROVIDER     |          |      SHARE       |          |     RECIPIENT         |
|                     |          |                  |          |                       |
|  Unity Catalog      |  create  |  "airlines_share"|  grant   |  External Org /       |
|  +--------------+   | -------> |                  | -------> |  Databricks Workspace |
|  | airlines DB  |   |          |  Tables:         |          |                       |
|  |  - flights   |   |  add     |   - flights      |          |  Reads shared data    |
|  |  - carriers  |   | tables   |   - carriers     |          |  via open protocol    |
|  |  - airports  |   | -------> |   - airports     |          |  or Databricks UI     |
|  +--------------+   |          +------------------+          +-----------------------+
+---------------------+
```

---

## Key Concepts Covered

This demo notebook covers the following Delta Sharing concepts end-to-end:

1. **Creating a Share** -- Define a named share object in Unity Catalog that acts as a logical container for the data you want to publish.
2. **Adding Tables to a Share** -- Register specific Delta tables (e.g., flights, carriers, airports) within the share so they become available to recipients.
3. **Creating Recipients** -- Set up recipient objects that represent external organizations or users, generating activation links or tokens for access.
4. **Granting Access** -- Assign recipients to shares with appropriate permissions.
5. **Accessing Shared Data** -- Consume shared tables from the recipient side using Databricks, Apache Spark, or pandas with the Delta Sharing Python connector.

---

## Prerequisites

Before running this demo, ensure you have the following:

- A **Databricks workspace** with **Unity Catalog** enabled.
- **Delta Sharing** enabled on the Unity Catalog metastore (metastore admin privileges required).
- Sufficient permissions to create catalogs, schemas, tables, shares, and recipients.
- (Optional) A second Databricks workspace or external environment to act as the recipient for end-to-end testing.

---

## Usage

### 1. Import the DBC Archive

1. Log in to your Databricks workspace.
2. Navigate to **Workspace** in the left sidebar.
3. Right-click your target folder and select **Import**.
4. Upload `delta_sharing_airlines.dbc`.
5. The notebook(s) will appear in your workspace ready to run.

### 2. Configure and Run

1. Open the imported notebook.
2. Attach it to a cluster running **Databricks Runtime 11.3+** (or later) with Unity Catalog access.
3. Follow the notebook cells in order -- they walk through:
   - Setting up sample airline data (flights, carriers, airports).
   - Creating a Delta Share and adding tables.
   - Creating a recipient and generating an activation link.
   - Demonstrating how the recipient accesses shared data.

### 3. Clean Up

The notebook includes cleanup cells at the end to remove shares, recipients, and sample data. Run these when you are finished to avoid leaving test objects in your metastore.

---

## Repository Contents

| File | Description |
|------|-------------|
| `delta_sharing_airlines.dbc` | Databricks archive containing the demo notebook(s) |
| `README.md` | This documentation file |
| `.gitignore` | Git ignore rules for Python and Databricks artifacts |

---

## References

- [Delta Sharing Overview (Databricks Documentation)](https://docs.databricks.com/en/delta-sharing/index.html)
- [Manage Shares in Unity Catalog](https://docs.databricks.com/en/delta-sharing/create-share.html)
- [Manage Recipients](https://docs.databricks.com/en/delta-sharing/create-recipient.html)
- [Delta Sharing Open Protocol (GitHub)](https://github.com/delta-io/delta-sharing)
- [Delta Sharing Python Connector](https://pypi.org/project/delta-sharing/)
- [Unity Catalog Documentation](https://docs.databricks.com/en/data-governance/unity-catalog/index.html)

---

## License

This project is provided as-is for educational and demonstration purposes.
