# Databricks MLflow Traces Observability Dashboard

This repository contains a pre-built Databricks SQL Dashboard designed to provide comprehensive observability for your GenAI applications. By analyzing MLflow traces exported to Delta tables in Unity Catalog, this dashboard gives you instant visibility into **LLM costs, token usage, agent tool performance, latency, and error rates.**

## Features
* **Dynamic Table Switching:** Instantly pivot between different environments (e.g., Staging vs. Production) using a single text entry widget.
* **Cost & Token Tracking:** Accurately estimates LLM costs based on input/output token usage across different models (OpenAI, Anthropic Claude, Databricks DBRX, Llama 3, etc.).
* **Component-Level Insights:** Breaks down latency and error rates not just for the overall trace, but for individual tools and LLM calls inside your chains/agents.

---

## Prerequisites
1. A Databricks Workspace with Databricks SQL (Serverless or Pro).
2. MLflow Tracing enabled for your GenAI applications.
3. Traces continuously logged/exported to a Delta table in Unity Catalog (standard table suffix: `mlflow_experiment_trace_otel_spans`).

---

## Installation & Setup

### Step 1: Import the Dashboard
1. Log in to your Databricks Workspace.
2. Navigate to **Dashboards** in the left sidebar.
3. Click the **Import** button in the top right corner.
4. Upload the provided [`Mlflow Traces Dashboard - template.lvdash.json`](./Mlflow%20Traces%20Dashboard%20-%20template.lvdash.json) file.

### Step 2: Configure the Default Source Table (Action Required)
By default, the dashboard's SQL queries are configured to look for a trace table located at `main.default.mlflow_experiment_trace_otel_spans`. **You must update this default value to match your actual catalog and schema path before the charts will render.**

1. Open the imported dashboard.
2. Click on the **Data** tab at the top of the screen.
3. You will see a list of datasets (e.g., `overall_trace_metrics`, `cost_metrics`, `tool_perf_metrics`). 
4. Select the first dataset. In the query editor pane, look at the **Parameters** section on the right side.
5. Click the **Gear icon (⚙️)** next to the `source_table` parameter.
6. Change the **Default Value** from `main.default.mlflow_experiment_trace_otel_spans` to your actual full table path (e.g., `prod_catalog.ai_schema.mlflow_experiment_trace_otel_spans`).
7. Click **Save**.
8. **Repeat steps 4-7 for EVERY dataset in the list.** (This ensures that if the dashboard loads without user input, it defaults to your primary production or staging table).

---

## How to Use the Dashboard

Once configured, navigate to the **Canvas** tab to view your data.

* **Source Table Input:** At the top of the dashboard, there is a text entry widget labeled "Source Table". You can use this to dynamically switch the data source. For example, if you are currently viewing production data, you can simply type `staging_catalog.ai_schema.mlflow_experiment_trace_otel_spans` and hit Enter to instantly reload all charts with staging data. **Note:** You must provide the full 3-level namespace (`catalog.schema.table`).
* **Global Date Range:** Use the date picker to filter all charts by a specific time window. 

## Customizing Cost Metrics
The `cost_metrics` dataset contains a SQL `CASE` statement that estimates costs based on the `model_name` found in the trace and current public pricing per 1M tokens. 

If you have negotiated custom pricing with your LLM provider, or if you are using newly released models, you can easily update the pricing logic:
1. Go to the **Data** tab.
2. Select the `cost_metrics` dataset.
3. Scroll down to the `calculated_costs` CTE.
4. Adjust the multipliers (e.g., `((input_tokens / 1e6) * 3.00) + ((output_tokens / 1e6) * 15.00)`) to reflect your actual pricing.
