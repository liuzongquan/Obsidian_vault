---
title: "How to Use Python UDF Logging for Pipeline Observability"
source: "Google Cloud Blog"
category: "综合"
score: 70
published: "2026-10-20T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/python-udf-logging-for-pipeline-observability-in-bigquery/"
tags: ["BigQuery", "Python UDF", "日志记录"]
---

# How to Use Python UDF Logging for Pipeline Observability

BigQuery Python UDF 新增日志功能，开发者可用标准 logging 库将结构化日志直接写入 Cloud Logging。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/python-udf-logging-for-pipeline-observability-in-bigquery/)

## 内容

We are announcing  a new [logging feature](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python#use_logging) that  is now available in Python User-Defined Function (UDF) in BigQuery. Developers can now use Python’s standard logging library directly inside BigQuery UDFs to emit structured logs seamlessly into Cloud Logging—with zero external plugins or custom connectors required.

While UDF logging enables a wide range of operational monitoring and debugging workflows, to demonstrate this feature we are showcasing an example for building fault-tolerant, resilient data pipelines. In the example below, we are capturing row-level diagnostic telemetry during query execution, so that teams can easily isolate problematic records, trigger real-time alerts, and triage issues via SQL without halting entire workloads.

In this post, we’ll show you how to get started with Python UDF logging and walk through an e-commerce event ingestion pipeline as a practical, end-to-end example.

## Architecture overview

![image1](https://storage.googleapis.com/gweb-cloudblog-publish/images/image1_D3BL7NE.max-1000x1000.jpg)

The workflow consists of three stages:

1. **Inline validation**: The Python UDF parses incoming JSON payloads. Valid records pass to the destination table; corrupted or non-compliant rows trigger `logging.error()` and return `NULL` to prevent query failure.
2. **Real-time alerting**: A Cloud Monitoring log-based metric notifies your team when error rates breach SLA thresholds.
3. **SQL triage & replay**: Data engineers query the quarantined payloads in BigQuery using standard SQL over the linked `_AllLogs` view, diagnose the root cause, and re-ingest recovered data.

Although this specific demonstration relies on Python for data validation and transformation, you can seamlessly integrate Python-driven logging and validation into pipelines that perform SQL-based transformations.

## Quickstart walkthrough: Step-by-step

### Step 1: Create the generic Python UDF

This UDF parses JSON and checks for a required field. If parsing fails or the required key is missing, it logs structured diagnostic JSON and returns `NULL`.

code\_block
:   <ListValue: [StructValue([('code', 'CREATE OR REPLACE FUNCTION `YOUR\_PROJECT.YOUR\_DATASET.safe\_parse\_json`(\r\n raw\_payload STRING,\r\n required\_key STRING\r\n)\r\nRETURNS STRING\r\nLANGUAGE python\r\nOPTIONS (entry\_point=\'safe\_parse\_json\', runtime\_version=\'python-3.11\')\r\nAS r\'\'\'\r\nimport json\r\nimport logging\r\n\r\ndef safe\_parse\_json(raw\_payload, required\_key):\r\n if not raw\_payload or raw\_payload.strip() == "":\r\n logging.warning(json.dumps({"error\_type": "EMPTY\_PAYLOAD"}))\r\n return None\r\n\r\n try:\r\n data = json.loads(raw\_payload)\r\n if required\_key and (required\_key not in data or data[required\_key] is None):\r\n logging.error(json.dumps({\r\n "error\_type": "MISSING\_REQUIRED\_KEY",\r\n "missing\_key": required\_key,\r\n "raw\_payload": raw\_payload[:200]\r\n }))\r\n return None\r\n return json.dumps(data)\r\n\r\n except Exception as e:\r\n logging.error(json.dumps({\r\n "error\_type": "JSON\_SYNTAX\_ERROR",\r\n "error\_message": str(e),\r\n "raw\_payload": raw\_payload[:200]\r\n }))\r\n return None\r\n\'\'\';'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f09621b5110>)])]>

### Step 2: Run ingestion with logging enabled

In this example, we simulate an e-commerce event ingestion pipeline processing incoming user actions (`click`, `view`, `checkout`). Our goal is to extract valid events into our clean analytics table while gracefully quarantining broken or missing-schema payloads.

Enable logging in your session with `SET @@udf.properties`:

code\_block
:   <ListValue: [StructValue([('code', 'SET @@udf.properties = JSON \'{"enableDebugOutput": true}\';\r\n\r\nCREATE OR REPLACE TABLE `YOUR\_PROJECT.YOUR\_DATASET.clean\_events` AS\r\nWITH sample\_events AS (\r\n SELECT \'evt\_001\' AS event\_id, \'{"user\_id": "usr\_101", "event": "click", "amount": 25.5}\' AS raw\_data UNION ALL\r\n SELECT \'evt\_002\' AS event\_id, \'corrupted\_json{\' AS raw\_data UNION ALL -- Syntax error\r\n SELECT \'evt\_003\' AS event\_id, \'{"event": "view"}\' AS raw\_data UNION ALL -- Missing required user\_id\r\n SELECT \'evt\_004\' AS event\_id, \'{"user\_id": "usr\_102", "event": "checkout", "amount": 99.0}\' AS raw\_data\r\n),\r\nparsed\_events AS (\r\n SELECT\r\n event\_id,\r\n `YOUR\_PROJECT.YOUR\_DATASET.safe\_parse\_json`(raw\_data, \'user\_id\') AS validated\_json\r\n FROM sample\_events\r\n)\r\nSELECT\r\n event\_id,\r\n JSON\_VALUE(validated\_json, \'$.user\_id\') AS user\_id,\r\n JSON\_VALUE(validated\_json, \'$.event\') AS event\_name,\r\n \'VALID\' AS status\r\nFROM parsed\_events\r\nWHERE validated\_json IS NOT NULL;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f09621b5310>)])]>

#### Ingestion Results

| **event\_id** | **user\_id** | **event\_name** | **status** |
| --- | --- | --- | --- |
| `evt_001` | `usr_101` | `click` | `VALID` |
| `evt_004` | `usr_102` | `checkout` | `VALID` |

The query succeeds without interruption while bad rows (2 and 3) are routed to Cloud Logging.

### Step 3: Set up real-time alerts on Cloud Logging

You can configure alerts to notify your on-call team as soon as malformed payloads exceed acceptable thresholds.

#### In the Google Cloud Console (1-Click)

1. In the Google Cloud Console, open **Logs Explorer**.
2. Paste the log filter for your UDF routine:

code\_block
:   <ListValue: [StructValue([('code', 'resource.type="bigquery.googleapis.com/ManagedRoutineInvocation"\r\nseverity>=ERROR'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f09621b4d10>)])]>

3. Click **Create alert** in the top action bar.

4. Set your notification channels (e.g., Slack, PagerDuty, or Email) and save the policy.

### Step 4: Triage bad rows with BigQuery Log Analytics

"Note: To query your logs via BigQuery SQL, ensure you have enabled [BigQuery Log Analytics](https://cloud.google.com/logging/docs/log-analytics) on your Cloud Logging bucket and created a linked dataset."

Query the quarantined payloads using BigQuery SQL via the linked `_AllLogs` view:

code\_block
:   <ListValue: [StructValue([('code', "SELECT\r\n timestamp,\r\n severity,\r\n JSON\_VALUE(json\_payload.error\_type) AS error\_type,\r\n JSON\_VALUE(json\_payload.missing\_key) AS missing\_key,\r\n JSON\_VALUE(json\_payload.raw\_payload) AS raw\_payload\r\nFROM `YOUR\_PROJECT.YOUR\_LOGS\_LINKED\_DATASET.\_AllLogs`\r\nWHERE log\_name LIKE '%managed\_routine\_output%'\r\nORDER BY timestamp DESC\r\nLIMIT 10;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f09621b6590>)])]>

#### Log Analytics output

| **timestamp** | **severity** | **error\_type** | **missing\_key** | **raw\_payload** |
| --- | --- | --- | --- | --- |
| `2026-09-17 18:35:50` | `ERROR` | `MISSING_REQUIRED_KEY` | `user_id` | `{"event": "view"}` |
| `2026-09-17 18:35:50` | `ERROR` | `JSON_SYNTAX_ERROR` | null | `corrupted_json{` |

## Recovering data

Because full raw payloads are preserved in Cloud Logging, you can recover quarantined records directly with SQL once upstream data is fixed:

code\_block
:   <ListValue: [StructValue([('code', "-- 1. Replay and recover quarantined rows from Cloud Logging sink table\r\nINSERT INTO `YOUR\_PROJECT.YOUR\_DATASET.clean\_events` (event\_id, user\_id, event\_name, status)\r\nSELECT\r\n 'evt\_003\_recovered' AS event\_id,\r\n 'default\_user' AS user\_id, -- Apply fallback default for the missing field\r\n JSON\_VALUE(JSON\_VALUE(json\_payload.raw\_payload), '$.event') AS event\_name,\r\n 'RECOVERED' AS status\r\nFROM `YOUR\_PROJECT.YOUR\_LOGS\_LINKED\_DATASET.\_AllLogs`\r\nWHERE JSON\_VALUE(json\_payload.error\_type) = 'MISSING\_REQUIRED\_KEY'\r\n\r\n-- 2. Inspect the final clean destination table\r\nSELECT event\_id, user\_id, event\_name, status\r\nFROM `YOUR\_PROJECT.YOUR\_DATASET.clean\_events`\r\nORDER BY event\_id;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f09621b5250>)])]>

#### Final `clean_events` Table Result:

|  |  |  |  |
| --- | --- | --- | --- |
| **event\_id** | **user\_id** | **event\_name** | **status** |
| `evt_001` | `usr_101` | `click` | `VALID` |
| `evt_004` | `usr_102` | `checkout` | `VALID` |
| **evt\_003\_recovered** | **default\_user** | **view** | **RECOVERED** |

All valid and recovered data is now unified in the production table without any data loss.

## Other use cases

* **Shadow execution & safe migrations**: Run legacy and new business logic side-by-side in a UDF. Return the legacy result to production while logging calculation differences to Cloud Logging.
* **PII redaction auditing**: Mask sensitive tokens (such as SSNs or account numbers) before writing to BigQuery, while emitting anonymized audit events to Cloud Logging.
* **ML inference drift**: Log warnings when embedded scoring logic encounters out-of-vocabulary inputs or low model confidence.

## Best practices

* **Enable debug output**: Include `SET @@udf.properties = JSON '{"enableDebugOutput": true}';` in the session where you want logs captured.
* **Avoid sensitive data in logs**: Cloud Logging is visible to users with Logging Viewer permissions. Do not log credentials or secrets.
* **Cost management**: On high-throughput pipelines, log selectively (e.g., only on errors or via sampling) to manage logging ingestion volume.

## Getting started

* [BigQuery Python UDF Documentation](https://cloud.google.com/bigquery/docs/user-defined-functions-python)
* [BigQuery Log Analytics Overview](https://cloud.google.com/logging/docs/log-analytics)
