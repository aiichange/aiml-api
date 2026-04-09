# DE Prompt Library v1

This library provides six reusable prompts for common Data Engineering workflows. Each entry includes purpose, template, sample input, and sample output.

---

## 1) SQL Generation Prompt

**Purpose:** Generate production-quality BigQuery SQL from a business question and schema details.

**Template text:**
```text
Act as a senior Data Engineer.
Generate BigQuery SQL for the following requirement:

Requirement:
{business_question}

Schema:
{schema_details}

Constraints:
- Use Standard SQL
- Use explicit column names
- Add comments for major logic
- Avoid SELECT *

Return only SQL.
```

**Sample input:**
- `business_question`: "What is weekly gross revenue and order count by country for completed orders in the last 90 days?"
- `schema_details`:
  - `analytics.orders(order_id STRING, customer_id STRING, order_ts TIMESTAMP, order_status STRING, country STRING, total_amount NUMERIC)`

**Sample output:**
```sql
-- Weekly revenue and order count by country for completed orders in last 90 days
WITH filtered_orders AS (
  SELECT
    order_id,
    country,
    DATE(order_ts) AS order_date,
    total_amount
  FROM `analytics.orders`
  WHERE order_status = 'COMPLETED'
    AND order_ts >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
)
SELECT
  DATE_TRUNC(order_date, WEEK(MONDAY)) AS week_start_date,
  country,
  COUNT(DISTINCT order_id) AS completed_order_count,
  SUM(total_amount) AS gross_revenue
FROM filtered_orders
GROUP BY
  week_start_date,
  country
ORDER BY
  week_start_date,
  country;
```

---

## 2) Schema Documentation Prompt

**Purpose:** Produce clear, business-friendly schema documentation in markdown table format.

**Template text:**
```text
Act as a data documentation specialist.
Create documentation for this table schema.

Table name:
{table_name}

Columns:
{column_list}

For each column, provide:
- business meaning
- datatype
- likely usage
- sensitivity note if applicable

Return in markdown table format.
```

**Sample input:**
- `table_name`: `analytics.customer_profile`
- `column_list`:
  - `customer_id STRING`
  - `email STRING`
  - `signup_date DATE`
  - `lifetime_value NUMERIC`
  - `country_code STRING`

**Sample output:**
```markdown
| Column | Business Meaning | Datatype | Likely Usage | Sensitivity Note |
|---|---|---|---|---|
| customer_id | Unique identifier for each customer | STRING | Joins across customer, orders, and support datasets | Low sensitivity (internal identifier) |
| email | Customer's primary email address | STRING | Communication, account recovery, identity matching | High sensitivity (PII) |
| signup_date | Date customer registered | DATE | Cohort analysis, retention trend reporting | Low sensitivity |
| lifetime_value | Total net revenue from customer to date | NUMERIC | Segmentation, CLV modeling, campaign targeting | Medium sensitivity (commercially sensitive) |
| country_code | ISO country code of customer residence | STRING | Regional reporting, localization, tax handling | Low sensitivity |
```

---

## 3) Error Explanation Prompt

**Purpose:** Explain technical errors in plain language with practical remediation.

**Template text:**
```text
Act as a senior Data Engineer mentor.
Explain the following error in simple terms:

Error:
{error_message}

Code or SQL:
{code_block}

Provide:
1. root cause
2. likely reason
3. fix steps
4. prevention tips
```

**Sample input:**
- `error_message`: `Column 'customer_id' contains an ambiguous reference at [8:12]`
- `code_block`:
```sql
SELECT customer_id, COUNT(*)
FROM analytics.orders o
JOIN analytics.customers c
  ON o.customer_id = c.customer_id
GROUP BY customer_id;
```

**Sample output:**
```text
1. Root cause
Both joined tables have a column named customer_id, and the query references it without a table alias.

2. Likely reason
In joins, unqualified column names become ambiguous when the same name exists in more than one table.

3. Fix steps
- Qualify the selected and grouped columns using aliases.
- Example fix:
  SELECT o.customer_id, COUNT(*)
  FROM analytics.orders o
  JOIN analytics.customers c ON o.customer_id = c.customer_id
  GROUP BY o.customer_id;

4. Prevention tips
- Always prefix columns with table aliases in multi-table queries.
- Enable SQL linting rules for unqualified columns.
- Use code review checklists for join queries.
```

---

## 4) Data Quality Rule Creation Prompt

**Purpose:** Generate actionable dataset-specific quality checks with severity and remediation guidance.

**Template text:**
```text
Act as a data quality engineer.
Create 5 data quality checks for the following dataset:

Dataset description:
{dataset_description}

Columns:
{column_list}

For each rule provide:
- rule_name
- purpose
- SQL or logic
- severity
- expected remediation
Return in JSON.
```

**Sample input:**
- `dataset_description`: "Daily ecommerce order fact table used for finance and operations reporting."
- `column_list`: `order_id STRING, customer_id STRING, order_date DATE, order_status STRING, total_amount NUMERIC, currency STRING`

**Sample output:**
```json
[
  {
    "rule_name": "order_id_not_null",
    "purpose": "Ensure each order record has a primary identifier",
    "sql_or_logic": "SELECT COUNT(*) AS failed_rows FROM analytics.fact_orders WHERE order_id IS NULL",
    "severity": "critical",
    "expected_remediation": "Block downstream load and backfill missing order_id from source transaction system"
  },
  {
    "rule_name": "order_id_unique",
    "purpose": "Prevent duplicate orders in fact table",
    "sql_or_logic": "SELECT order_id, COUNT(*) c FROM analytics.fact_orders GROUP BY order_id HAVING c > 1",
    "severity": "critical",
    "expected_remediation": "Deduplicate by ingestion timestamp and enforce unique-key merge logic"
  },
  {
    "rule_name": "valid_order_status",
    "purpose": "Restrict status values to known lifecycle states",
    "sql_or_logic": "SELECT DISTINCT order_status FROM analytics.fact_orders WHERE order_status NOT IN ('PENDING','COMPLETED','CANCELLED','REFUNDED')",
    "severity": "high",
    "expected_remediation": "Map unexpected statuses in transformation layer or update controlled vocabulary"
  },
  {
    "rule_name": "total_amount_non_negative",
    "purpose": "Detect impossible negative order totals",
    "sql_or_logic": "SELECT COUNT(*) AS failed_rows FROM analytics.fact_orders WHERE total_amount < 0",
    "severity": "high",
    "expected_remediation": "Validate source calculations and correct sign handling in ETL"
  },
  {
    "rule_name": "currency_iso_format",
    "purpose": "Ensure currency code follows 3-letter ISO format",
    "sql_or_logic": "SELECT COUNT(*) AS failed_rows FROM analytics.fact_orders WHERE currency IS NULL OR NOT REGEXP_CONTAINS(currency, r'^[A-Z]{3}$')",
    "severity": "medium",
    "expected_remediation": "Normalize currency values and apply lookup validation during ingestion"
  }
]
```

---

## 5) Pipeline Description Prompt

**Purpose:** Convert technical pipeline details into clear documentation for engineers and stakeholders.

**Template text:**
```text
Act as a senior Data Engineer.
Describe this pipeline in a clear step-by-step way for documentation.

Pipeline details:
{pipeline_info}

Include:
- source
- ingestion
- transformation
- validation
- destination
- failure points
- monitoring suggestions
```

**Sample input:**
- `pipeline_info`: "Orders are extracted hourly from PostgreSQL, landed in GCS as parquet, transformed in BigQuery, validated with row-count and null checks, then published to marts.orders_daily. Airflow orchestrates all tasks."

**Sample output:**
```markdown
1. **Source**
   - Hourly incremental extracts are read from the PostgreSQL `orders` OLTP table.

2. **Ingestion**
   - Extracted data is written to Google Cloud Storage in partitioned Parquet files (`gs://raw/orders/dt=YYYY-MM-DD/`).

3. **Transformation**
   - BigQuery SQL models standardize data types, derive business metrics (e.g., net revenue), and conform statuses.

4. **Validation**
   - Data quality checks compare source vs target row counts, verify key non-null columns, and validate status domain values.

5. **Destination**
   - Curated data is loaded into `marts.orders_daily` for BI dashboards and downstream analytics.

6. **Failure points**
   - Source extraction timeout, schema drift in PostgreSQL, corrupt Parquet files, and BigQuery job failures.

7. **Monitoring suggestions**
   - Track task SLA in Airflow, add alerting on row-count deltas >5%, and monitor BigQuery job errors with centralized logging.
```

---

## 6) dbt Model Stub Prompt

**Purpose:** Bootstrap a dbt model with clean naming, comments, and starter tests.

**Template text:**
```text
Act as a dbt developer.
Create a starter dbt model for this transformation.

Source table:
{source_table}

Business logic:
{logic}

Include:
- select statement
- alias-friendly naming
- comments
- 3 suggested tests
- one short schema.yml stub
```

**Sample input:**
- `source_table`: `raw.orders`
- `logic`: "Keep completed orders only, compute order_date from timestamp, and rename total_amount to gross_revenue."

**Sample output:**
```text
-- models/staging/stg_orders.sql
WITH src_orders AS (
    SELECT
        order_id,
        customer_id,
        order_timestamp,
        order_status,
        total_amount
    FROM {{ source('raw', 'orders') }}
)
SELECT
    order_id,
    customer_id,
    DATE(order_timestamp) AS order_date,
    total_amount AS gross_revenue
FROM src_orders
WHERE order_status = 'COMPLETED';

# models/staging/stg_orders.yml
version: 2

models:
  - name: stg_orders
    columns:
      - name: order_id
        tests:
          - not_null
          - unique
      - name: gross_revenue
        tests:
          - not_null
```

---

## Suggested Hands-On Workflow

1. Store all 6 prompts in a markdown or YAML file.
2. Test each prompt in Claude or OpenAI Playground.
3. Refine wording until outputs are consistent.
4. Convert them into LangChain `PromptTemplate` objects.
5. Save as your team's **DE Prompt Library v1**.

