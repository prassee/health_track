In the **Push Approach**, your Spark job acts as the "bridge." Because the OpenLineage Spark Agent lives inside the Spark Driver, it is perfectly positioned to see both the **Iceberg inputs** (Silver) and the **JDBC/ClickHouse outputs** (Gold).

Here is exactly how that lineage is visualized and captured in Marquez:

### 1. How the Lineage is Captured

When your Spark job executes a `write` command to ClickHouse, the OpenLineage listener inspects the Spark **Logical Plan**. It identifies:

* **Source:** The Iceberg table (Silver) managed by Polaris in MinIO.
* **Target:** The JDBC connection string and table name in ClickHouse.

Even though ClickHouse is a separate system, the Spark Agent treats it as a **JDBC Dataset**.

### 2. Visualization in Marquez

When you open the Marquez UI, you will see a connected graph:

* **Silver Node (Dataset):** Represented as `s3://silver-bucket/namespace/table`.
* **The Job Node (Process):** Your Spark Job (e.g., `silver_to_gold_etl`).
* **Gold Node (Dataset):** Represented as a JDBC URI (e.g., `jdbc:clickhouse://clickhouse:8123/gold_db/sales_summary`).

### 3. Required Configuration for "Push" Lineage

To ensure the Gold layer appears correctly in the lineage graph, you must use the standard Spark Dataframe API for your write. OpenLineage can "see" these specific commands:

```python
# The OpenLineage Agent will capture this write automatically
gold_df.write \
    .format("jdbc") \
    .option("url", "jdbc:clickhouse://clickhouse:8123/default") \
    .option("dbtable", "gold_sales_metrics") \
    .option("user", "default") \
    .option("password", "") \
    .save()

```

### 4. Critical Settings for Marquez Clarity

To make the "Gold" node look clean in your visualization, use the **Dataset Naming** configuration. By default, JDBC lineage can look messy (long URLs). You can group them by adding this to your `spark-submit`:

| Config Property | Value | Purpose |
| --- | --- | --- |
| `spark.openlineage.namespace` | `medallion_prod` | Groups all Silver and Gold jobs in one view. |
| `spark.openlineage.parentJobName` | `daily_warehouse_sync` | Links the Spark job to a higher-level Airflow DAG (if used). |

---

### The "Bridge" Benefit

The biggest advantage of the **Push** approach with OpenLineage is **Column-Level Lineage**.
In Marquez, you can click on a specific column in your **Gold ClickHouse table** (e.g., `total_revenue`), and the UI will highlight exactly which columns from the **Silver Iceberg table** (e.g., `price` and `quantity`) were used to calculate it.

### Limitations to Keep in Mind

* **ClickHouse Internal Logic:** If ClickHouse performs further transformations *internally* (like a Materialized View inside ClickHouse), Spark and OpenLineage will **not** see that. The lineage will end at the table Spark wrote to.
* **Native Connectors:** If you use a specialized "ClickHouse Native Connector" (not JDBC), ensure it is the **DataSourceV2** version, as OpenLineage has the best support for V2.

**Would you like to see a sample PySpark script that performs a transformation from an Iceberg Silver table and pushes it to ClickHouse to test this lineage?**