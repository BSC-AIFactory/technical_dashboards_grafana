# Grafana Dashboard Setup with DuckDB

This guide explains how to install Grafana, connect it to a DuckDB database using its community plugin, and create dashboards for LLM observability data.

## Prerequisites

* **Grafana OSS** (v10.0 or later) or **Docker**.
* `curl` and `unzip` (if installing the plugin manually for Docker).
* The `agora-traces.csv` dataset (optional). You can convert it using the [LLM logs analysis and DuckDB setup](./notebooks/llm_logs_analysis_and_duckdb_setup.ipynb) notebook, or use the pre-generated database located in the [data directory](./data/llm_observability.duckdb).
* A DuckDB database containing:
  * A `main.llm_logs` table
  * A `main.llm_logs_by_tag` view

## About DuckDB

DuckDB is an open-source, in-process analytical database management system (OLAP) designed for fast, complex SQL queries on structured data. It is often described as "SQLite for analytics" because it runs inside a host application—such as a Python script, Jupyter notebook, or business intelligence tool—without requiring a separate server, network configuration, or external database administration.

DuckDB uses a vectorized, columnar storage and execution engine that processes data in batches rather than row by row. This makes it particularly effective for aggregations, joins, and window functions across millions of records. It integrates natively with Python data science libraries such as Pandas, Polars, and PyArrow, and can query local or remote files—including Parquet, CSV, and JSON—using standard SQL. Persistent DuckDB databases are stored in a single portable file.

## 1. Install Grafana and the DuckDB Plugin

### Option A: Using Docker (Recommended)

Because `motherduck-duckdb-datasource` is a community plugin hosted on GitHub (not in the official Grafana registry), download the latest release matching your CPU architecture (**Intel/AMD** or **ARM**) locally and mount it into the container.

1. **Download and extract the plugin for your architecture:**

   Go to the [motherduckdb/grafana-duckdb-datasource repository](https://github.com/motherduckdb/grafana-duckdb-datasource) and download the release archive (e.g., `motherduck-duckdb-datasource-0.4.1.zip` from the [v0.4.1 release page](https://github.com/motherduckdb/grafana-duckdb-datasource/releases#release-v0.4.1) under **Assets**). Extract it into a local `./plugins` directory.

   The official plugin `.zip` package includes executables for all platforms in the same folder, so you do not need to delete the ones you do not use:
   * `gpx_duckdb_datasource_windows_amd64.exe` — Windows (Intel/AMD)
   * `gpx_duckdb_datasource_darwin_amd64` — macOS (Intel)
   * `gpx_duckdb_datasource_darwin_arm64` — macOS (Apple Silicon M1/M2/M3/M4)
   * `gpx_duckdb_datasource_linux_amd64` — Linux or Docker on `amd64` architecture (or when using `--platform linux/amd64` on Apple Silicon)
   * `gpx_duckdb_datasource_linux_arm64` — Linux or Docker running natively on `arm64` architecture

2. **Start the Grafana container** mounting both `./plugins` and your `./data` directory (using `$(pwd)` so Docker receives absolute paths):

   ```bash
   docker run -d \
     -p 3000:3000 \
     --name=grafana-duckdb \
     -e "GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS=motherduck-duckdb-datasource" \
     -v "$(pwd)/plugins:/var/lib/grafana/plugins" \
     -v "$(pwd)/data:/data" \
     grafana/grafana-oss:latest-ubuntu
   ```

   Verify that the plugin loaded properly:

   ```bash
   docker logs grafana-duckdb 2>&1 | grep -iE "duckdb|Plugin registered"
   ```

   You should see `msg="Plugin registered" pluginId=motherduck-duckdb-datasource` with no `fork/exec` errors. Once running, the DuckDB plugin will be available in the Grafana web interface:

   ![DuckDB Plugin Installed](./img/01_duckDB_plugin.png)

   > **Note:** Make sure you run this command from the project root directory containing your `data/` folder (with `llm_observability.duckdb` inside), or replace `$(pwd)/data` with the absolute path to your data directory.

### Option B: Local Installation (Linux / macOS)

1. Install Grafana by following the [official Grafana installation documentation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/).
2. Download the latest release ZIP for your OS and architecture (`linux_amd64`, `linux_arm64`, `darwin_amd64`, or `darwin_arm64`) from the [motherduckdb/grafana-duckdb-datasource releases page](https://github.com/motherduckdb/grafana-duckdb-datasource/releases) and extract it into Grafana's plugins directory (typically `/var/lib/grafana/plugins`).
3. Allow the unsigned community backend plugin to load by exporting the environment variable (or editing `grafana.ini`) before starting the service:

   ```bash
   export GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS="motherduck-duckdb-datasource"
   sudo systemctl restart grafana-server
   ```

## 2. Sign In to Grafana

1. Open your browser and navigate to <http://localhost:3000>.
2. Sign in with the default credentials:
   * **Username:** `admin`
   * **Password:** `admin`
3. Grafana will prompt you to change the password on your first login (you can bypass this in local development environments by clicking **Skip**).

## 3. Connect DuckDB

1. In Grafana's left-hand sidebar menu, go to **Connections > Data sources**.
2. Click **+ Add new data source**.
3. Search for and select **DuckDB**.
4. In the **Database path** (or *Path*) field, enter the path to your `.duckdb` file:
   * If using the Docker container above: `/data/llm_observability.duckdb`
   * If using a local installation: `/absolute/path/to/data/llm_observability.duckdb`
   * *(Optional)* Check the **Read-only** box to prevent concurrent write locks if other processes are accessing the file.
5. Click **Save & test** and confirm that the green `Database Connection OK` message appears.

   ![DuckDB Data Source Configuration](./img/03_duckDB_DataSouce.png)

   ![DuckDB Connection Test OK](./img/04_duckDB_Datasource.png)

6. Verify in the **Explore** tab (left-hand sidebar) that you can query both the table and the view by running:

   ```sql
   SELECT * FROM main.llm_logs LIMIT 10;
   ```

   ```sql
   SELECT * FROM main.llm_logs_by_tag LIMIT 10;
   ```

   ![DuckDB Explore Query Results](./img/05_duckDB_explore.png)