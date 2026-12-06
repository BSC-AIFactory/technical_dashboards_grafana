# Grafana Dashboard Setup 

## 1. Sign In to Grafana

1. Open your browser and navigate to <http://localhost:3000>.
2. Sign in with the default credentials:
   * **Username:** `admin`
   * **Password:** `admin`
3. Grafana will prompt you to change the password on your first login (you can bypass this in local development environments by clicking **Skip**).




4. Verify in the **Explore** tab (left-hand sidebar) that you can query both the table and the view by running:

   ```sql
   SELECT * FROM main.llm_logs LIMIT 10;
   ```

   ```sql
   SELECT * FROM main.llm_logs_by_tag LIMIT 10;
   ```

   ![DuckDB Explore Query Results](./img/05_duckDB_explore.png)

## 2. Create the Dashboard and Visualizations

1. In the left-hand sidebar menu, go to **Dashboards**.
2. Click **New > New dashboard**.
3. For each of the following charts, click **+ Add visualization** (or **Add > Visualization** in the top bar), select **DuckDB** as the data source, and switch the query editor to **Code** (SQL) mode.

### 2.1. Area Chart: Daily Token Usage by Model

1. **SQL Query:**

   ```sql
   SELECT
       DATE_TRUNC('day', CAST(date AS TIMESTAMP)) AS time,
       model_name,
       SUM(total_tokens) AS total_tokens
   FROM main.llm_logs
   GROUP BY 1, 2
   ORDER BY 1 ASC;
   ```

2. **Visualization Type:** In the right-hand panel, select **Time series**.
3. **Configuration & Styling:**
   * **Title:** `Daily Token Usage`
   * Under the **Graph styles** section:
     * **Style:** `Lines`
     * **Fill opacity:** `35` (to give it the area chart fill effect)
     * **Show points:** `Always` (equivalent to *Show Markers*)
     * **Stack series:** `Normal`
4. Click **Apply** to return to the dashboard.

   ![Daily Token Usage Panel](./img/06_Panel_1.png)

### 2.2. Bar Chart: Performance by Model

1. **SQL Query:**

   ```sql
   SELECT
       model_name,
       SUM(prompt_tokens) AS "Prompt Tokens",
       SUM(completion_tokens) AS "Completion Tokens"
   FROM main.llm_logs
   GROUP BY model_name
   ORDER BY model_name;
   ```

2. **Visualization Type:** Select **Bar chart**.
3. **Configuration & Styling:**
   * **Title:** `Performance by Model`
   * Under **Bar chart options**:
     * **X Axis:** `model_name`
     * **Stacking:** `Off` (to display side-by-side grouped bars)
4. Click **Apply**.

   ![Performance by Model Panel](./img/07_Panel_2.png)

### 2.3. Bubble / Scatter Chart: Latency vs. Completion Tokens

Grafana provides the **XY Chart** panel to represent relationships between multiple numeric variables (X-axis, Y-axis, and point size).

1. **SQL Query:**

   ```sql
   SELECT
       id,
       model_name,
       completion_tokens,
       duration_ms,
       prompt_tokens
   FROM main.llm_logs
   WHERE completion_tokens IS NOT NULL
     AND duration_ms IS NOT NULL
     AND prompt_tokens IS NOT NULL;
   ```

2. **Visualization Type:** Select **XY Chart**.
3. **Axes & Series Configuration:**
   * **Title:** `Response Latency vs Completion Tokens`
   * **Series mapping:** Select `Auto` or group by `model_name` to color-code each series by model.
   * **X field:** `completion_tokens` (Label: `Completion Tokens`)
   * **Y field:** `duration_ms` (Label: `Duration (ms)`)
   * **Point size:** Select the `prompt_tokens` field and set **Max point size** to `25` or `30`.
4. Click **Apply**.

   ![Response Latency vs Completion Tokens Panel](./img/08_Panel_3.png)

### 2.4. Stacked Bar Chart: Daily Token Usage by Tag

1. **SQL Query:**

   ```sql
   SELECT
    DATE_TRUNC('day', CAST(date AS TIMESTAMP)) AS time,
    tag,
    SUM(total_tokens) AS "Total Tokens"
      FROM main.llm_logs_by_tag
      WHERE CAST(date AS TIMESTAMP) >= TIMESTAMP '2026-09-01 00:00:00'
      AND CAST(date AS TIMESTAMP) <  TIMESTAMP '2026-10-01 00:00:00'
      GROUP BY 1, 2
      ORDER BY 1 ASC;
   ```

   *(Note: If the column in your view is named `tag_list`, replace `tag` with `tag_list`.)*

2. **Visualization Type:** Select **Time series** (or **Bar chart**).
3. **Configuration & Styling:**
   * **Title:** `Daily Token Usage by Tag`
   * Under **Graph styles**:
     * **Style:** `Bars`
     * **Stack series:** `Normal`
   * Under **Axis**:
     * **Label:** `Total Tokens`
4. Click **Apply**.

   ![Daily Token Usage by Tag Panel](./img/09_panel_4.png)

### 2.5. Bonus Panel (Table): Model Results & Throughput Summary

This **Table** panel aggregates overall results per model—including generation speed (`tokens/sec`)—while filtering out incomplete or zero-duration records.

1. **SQL Query:**

   ```sql
   SELECT
       model_name AS "Model",
       COUNT(*) AS "Total Requests",
       ROUND(AVG(duration_ms), 1) AS "Avg Latency (ms)",
       ROUND(SUM(completion_tokens) / NULLIF(SUM(duration_ms) / 1000.0, 0), 1) AS "Output Tokens/sec",
       SUM(total_tokens) AS "Total Tokens"
   FROM main.llm_logs
   WHERE duration_ms > 0
     AND completion_tokens IS NOT NULL
   GROUP BY model_name
   ORDER BY "Total Requests" DESC;
   ```

2. **Visualization Type:** Select **Table**.
3. **Configuration & Styling (Cell Bars):**
   * **Title:** `Model Results Summary`
   * In the right-hand panel, click **+ Add field override** (under the *Overrides* tab).
   * Select **Fields with type > Number**.
   * Add the property **Cell options > Cell type** and select `Bar gauge` (this adds horizontal progress bars inside numeric cells, equivalent to *Show Cell Bars* in Superset).
4. Click **Apply**.

   ![Model Results Summary Panel](./img/10_panel_5.png)
   ![Model Results Summary Panel](./img/10_panel_5.png)

## 5. Add Interactive Filters (Variables) and Save

To allow users to filter the entire dashboard by model (`model_name`) interactively:

1. From the main dashboard view, click the gear icon (**Dashboard settings**) in the top-right corner.
2. Go to the **Variables** tab and click **+ Add variable**.
3. Configure the variable with the following settings:
   * **Name:** `model`
   * **Label:** `Model`
   * **Data source:** `DuckDB`
   * **Query:**

     ```sql
     SELECT DISTINCT model_name FROM main.llm_logs ORDER BY model_name;
     ```

   * Enable **Multi-value** and **Include All option**.
4. Click **Apply** and return to the dashboard.
5. *(Optional)* To make your panels respond to the filter, add the `WHERE model_name IN (${model:sqlstring})` clause to each panel's SQL query.
6. Arrange and resize the five panels by dragging their corners on the canvas.
7. Click **Save dashboard** (floppy disk icon at the top), title it `LLM Observability Dashboard`, and save your changes.

## Useful Notes

* **Stop and restart the Docker container:**

  ```bash
  sudo docker stop grafana-duckdb
  sudo docker start grafana-duckdb
  ```

* **Time range in Grafana:** If the `agora-traces.csv` dataset contains historical dates, remember to adjust the time picker in the top-right corner of Grafana (for example, *Last 1 year* or the exact date range of your dataset) so that time-series panels display data properly.

* **Export Dashboard:** You can export your entire dashboard configuration as a portable JSON file from **Dashboard settings > JSON Model** to version-control it in your repository.