---
title: "Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents"
source: "Google Cloud Blog"
category: "综合"
score: 76
published: "2026-12-01T11:44:00+08:00"
link: "https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents/"
tags: ["ADK", "NL2SQL", "自定义评估指标"]
---

# Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents

Google Cloud 介绍如何在 ADK 中为 NL2SQL 数据 Agent 设计语义化自定义评估指标，以避免机械的字符串匹配。

[阅读原文](https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents/)

## 内容

Enterprise Natural Language to SQL (NL2SQL) systems have evolved from single-shot query translators into autonomous data agents. Built with frameworks like Google's [Agent Development Kit (ADK)](https://adk.dev/) and connected to cloud data warehouses like BigQuery, these agents inspect schemas, validate queries, and synthesize answers from live data.

While ADK makes it straightforward to build an NL2SQL data agent, you need metrics that are tailored to SQL semantics to prove that the agent is accurate, reliable, and ready for production. Built-in ADK criteria, such as the `tool_trajectory_avg_score` (which checks for an exact match on tool arguments, including the raw SQL string) and the `response_match_score` (which measures word overlap by using ROUGE-1) often fall short because they penalize valid, helpful variations in LLM-generated SQL queries. When you design a [**custom evaluation metric in ADK**](https://adk.dev/evaluate/custom_metrics/), you can replace brittle string or table checks with deterministic, domain-aware evaluation. In this post, we'll walk through the five SQL evaluation traps that break standard benchmarks and show you how to build and run a custom semantic SQL evaluator in ADK.

## **The evaluator's dilemma**

The evaluator's dilemma stems from a fundamental mismatch between rigid test assertions and flexible SQL semantics. A generated query can return the exact business answer that a user needs while still failing **Exact String Match**, comparing raw SQL text, or **Naive Table Diff**,comparing result tables cell-by-cell by column header and row position.

Standard evaluation tools assume that there's only one valid way to write a SQL query or structure a result set. This rigidity penalizes capable agents for cosmetic or user-friendly improvements, such as aliasing cryptic column headers or returning helpful context columns.

To accurately evaluate modern data agents, you can combine built-in and custom metrics in ADK across three layers:

1. **Trajectory evaluation (built-in ADK metric):** Verify that the agent calls the right database tools in sequence by using the `tool_trajectory_avg_score` criterion that's configured with the `match_type` field set to `IN_ORDER` and the `ignore_args` field set to `true`, so the criterion doesn't flag valid SQL syntax variations as tool-argument failures.
2. **Deterministic semantic equivalence (custom ADK metric):** Normalize both the gold-standard result set and the agent's predicted result set into a standard form to verify data equivalence at zero LLM token cost.
3. **Rubric-Based evaluation (LLM-as-a-Judge metric):** Use the `rubric_based_final_response_quality_v1` criterion to confirm that any extra context columns are genuinely helpful and that the agent's natural-language summary matches the returned data.

![designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents-adk-3-layer-eval-architecture](https://storage.googleapis.com/gweb-cloudblog-publish/images/designing-custom-evaluation-metrics-in-adk.max-1000x1000.png)

Before you design your custom deterministic metric in ADK, examine the five SQL scenarios where standard metrics fail.

## **The five hidden complexities of SQL evaluation**

When you rely solely on Exact String Match or Naive Table Diff, your evaluation pipeline will flag false negatives across five common scenarios.

### **1. The alias problem: different column names**

An LLM-powered agent often improves output readability by aliasing column names with the `AS` keyword. Your database schema might store a cryptic identifier like the `prod_sale_rev_fy25` column, whereas the agent presents it as "Revenue FY2025".

Gold Standard Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT prod\_name, prod\_sale\_rev\_fy25 FROM sales WHERE region = 'NA';"), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4384f5bd0>)])]>

Gold Result Set:

| **prod\_name** | **prod\_sale\_rev\_fy25** |
| --- | --- |
| Photon Blaster | 150000 |
| Gravity Boots | 220000 |

LLM Predicted Query:

code\_block
:   <ListValue: [StructValue([('code', 'SELECT prod\_name AS "Product Name", prod\_sale\_rev\_fy25 AS "Revenue FY2025" FROM sales WHERE region = \'NA\';'), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff42b142f50>)])]>

LLM Result Set:

| **Product Name** | **Revenue FY2025** |
| --- | --- |
| Photon Blaster | 150000 |
| Gravity Boots | 220000 |

Although the agent's query is more readable for a business user, both Exact String Match and Naive Table Diff fail because the output column headers differ.

### **2. The permutation problem: different column order**

The sequence of columns in a `SELECT` clause doesn't change the semantic meaning of the returned data. An agent might select the required columns in a different order than the gold-standard query.

Gold Standard Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT user\_id, email, last\_login FROM users WHERE status = 'active';"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4384d4d10>)])]>

Gold Result Set:

| **user\_id** | **email** | **last\_login** |
| --- | --- | --- |
| 101 | [abc@example.com](mailto:abc@example.com) | 2026-08-17 |
| 102 | [xyz@example.com](mailto:xyz@example.com) | 2026-08-18 |

LLM Predicted Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT email, last\_login, user\_id FROM users WHERE status = 'active';"), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff42b3c6890>)])]>

LLM Result Set:

| **email** | **last\_login** | **user\_id** |
| --- | --- | --- |
| [abc@example.com](mailto:abc@example.com) | 2026-08-17 | 101 |
| [xyz@example.com](mailto:xyz@example.com) | 2026-08-18 | 102 |

Naive Table Diff marks this query as a failure even though every record contains the exact requested attributes.

### **3. The sorting problem: different row order**

Unless a prompt explicitly requires a sorted ranking with an `ORDER BY` clause, the SQL standard doesn't guarantee row order. Two identical queries can return rows in different sequences depending on parallel execution plans in distributed warehouses like BigQuery.

Gold Standard Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT ticket\_id, priority FROM support\_tickets WHERE assignee = 'abc';"), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff439e864d0>)])]>

Gold Result Set:

| **ticket\_id** | **priority** |
| --- | --- |
| A-101 | P1 |
| A-103 | P2 |
| A-102 | P1 |

LLM Predicted Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT ticket\_id, priority FROM support\_tickets WHERE assignee = 'abc';"), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382deb90>)])]>

LLM Result Set:

| **ticket\_id** | **priority** |
| --- | --- |
| A-103 | P2 |
| A-101 | P1 |
| A-102 | P1 |

Naive Table Diff fails when it enforces an arbitrary row order on unordered queries. Conversely, if a prompt explicitly asks for a ranked or sorted list, such as "top 5 customers", then your evaluator should enforce row order for that test case.

### **4. The data type and precision problem**

An agent's query might return values in a different but mathematically equivalent data type or numeric precision. For example, a gold-standard query might explicitly cast a column to the `DECIMAL(10, 2)` data type, while the agent selects the raw numeric column.

Gold Standard Query:

code\_block
:   <ListValue: [StructValue([('code', 'SELECT item, CAST(price AS DECIMAL(10, 2)) as price FROM products;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382dd510>)])]>

Gold Result Set:

| **item** | **price** |
| --- | --- |
| Quantum Widget | 99.50 |
| Flux Capacitor | 1200.00 |

LLM Predicted Query:

code\_block
:   <ListValue: [StructValue([('code', 'SELECT item, price FROM products;'), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382df850>)])]>

LLM Result Set:

| **item** | **price** |
| --- | --- |
| Quantum Widget | 99.5 |
| Flux Capacitor | 1200 |

Mathematically, `99.50` and `99.5` are equal, but unnormalized string or type comparisons in a Naive Table Diff flag this result as an error.

### **5. The superset problem: extra, helpful columns**

Capable data agents often anticipate follow-up questions by including relevant context columns. When a user asks, "Show me the names of our active projects," a minimal query returns only the `project_name` column, whereas a helpful agent also includes the `project_lead` and `due_date` columns.

Gold Standard Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT project\_name FROM projects WHERE status = 'active';"), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382dd9d0>)])]>

Gold Result Set:

| **project\_name** |
| --- |
| Project Phoenix |
| Project Chimera |

LLM Predicted Query:

code\_block
:   <ListValue: [StructValue([('code', "SELECT project\_name, project\_lead, due\_date FROM projects WHERE status = 'active';"), ('language', 'lang-sql'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382dd790>)])]>

LLM Result Set:

| **project\_name** | **project\_lead** | **due\_date** |
| --- | --- | --- |
| Project Phoenix | abc | 2027-01-31 |
| Project Chimera | xyz | 2027-03-15 |

Naive Table Diff rejects the predicted table because it contains three columns instead of one, penalizing the agent for providing useful context.

## **Blueprint for a custom semantic metric in ADK**

When built-in ADK criteria can't express a domain-specific rule like SQL result-set equivalence, ADK lets you author a custom Python metric and register it through the `custom_metrics` field in your evaluation config. To prevent a flawed query from passing by coincidence, pair this evaluator with realistic, multi-row test fixtures.

Our custom metric normalizes gold-standard and predicted result sets through a methodical six-step pipeline:

1. **Standard value normalization:** Cast numbers (int, float, Decimal, and numeric strings) to floats that are rounded to a fixed precision, convert dates and timestamps to ISO-8601 strings, and strip whitespace from text.
2. **Column alignment by value counts:** Represent each column as an unordered frequency counter (`collections.Counter`) of its normalized values. Match each gold column only against predicted columns that share identical value counts, neutralizing column aliases (AS).
3. **Superset column filtering:** When the `allow_superset` parameter is `True`, require at least as many predicted columns as gold columns (m >= k), match only the required gold columns, and ignore extra context columns.
4. **One-to-One column mapping:** Identify a valid one-to-one mapping between every gold column and a distinct candidate predicted column.
5. **Order-invariant row hashing:** Project the predicted rows through the candidate column mapping and count the row tuples with the `collections.Counter` class so the comparison is invariant to row order.
6. **Equality verdict:** Return a boolean match verdict with the matched column mapping for debugging. The ADK metric wrapper converts the verdict into a pass/fail `EvaluationResult` object.

![designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents-semantic-sql-evaluator-pipeline](https://storage.googleapis.com/gweb-cloudblog-publish/images/designing-custom-evaluation-metrics-in-adk.max-1000x1000_raMlAzS.png)

## **Step-by-step implementation**

The following sections provide a step by step implementation to build the evaluator in a single Python module (`nl2sql_custom_metric.py`) and how to wire the evaluator into ADK.

### **1. Imports and standard value normalization**

Import the required Python standard library modules alongside ADK's evaluation types. The `SemanticSQLEvaluator` evaluates the semantic values between the gold result set and the predicted LLM result set. The evaluator uses the `_norm` helper to resolve **complexity 4, the data types and precision problem,** by converting integers, floats, `Decimal` objects, and numeric strings (such as `"99.50"` returned by database drivers) into rounded floats, formatting dates as ISO strings, and trimming text whitespace. If your schema stores leading-zero codes (like `"02134"` zip codes) or 64-bit integer IDs as strings, you should keep those columns as strings so they are not converted to floats.

The following code shows a sample implementation to configure imports and a class to normalize standard value in `nl2sql_custom_metric.py`:

code\_block
:   <ListValue: [StructValue([('code', 'import collections\r\nfrom datetime import date, datetime\r\nfrom decimal import Decimal\r\nimport itertools\r\nfrom typing import Any\r\n\r\nfrom google.adk.evaluation.eval\_case import ConversationScenario, Invocation, get\_all\_tool\_responses\r\nfrom google.adk.evaluation.eval\_metrics import EvalMetric\r\nfrom google.adk.evaluation.evaluator import EvalStatus, EvaluationResult, PerInvocationResult\r\n\r\nclass SemanticSQLEvaluator:\r\n """Evaluates semantic equivalence between gold and predicted SQL result sets."""\r\n\r\n def \_\_init\_\_(self, precision: int = 4):\r\n self.precision = precision\r\n\r\n def \_norm(self, val: Any) -> Any:\r\n if val is None or isinstance(val, bool):\r\n return val\r\n if isinstance(val, (float, Decimal, int)):\r\n return round(float(val), self.precision)\r\n if isinstance(val, (datetime, date)):\r\n return val.isoformat()\r\n if isinstance(val, str):\r\n try:\r\n return round(float(val.strip()), self.precision)\r\n except ValueError:\r\n return val.strip()\r\n return str(val).strip()'), ('language', 'lang-py'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382ddb50>)])]>

### **2. Shape validation and column alignment by value counts**

To implement the evaluate method, perform the following actions:

1. Verify that the row counts and column counts are compatible.
2. Normalize both tables (`g_mat`and `p_mat``)` into 2D matrices.
3. Compute a `collections.Counter` object of value counts(`g_cnts` and `p_cnts`) for every column.
4. Compare each predicted column to a gold column. If both columns contain the exact same value, it is considered a match.

When you compute a `collections.Counter`object, this action helps you solve **complexity 1, the column aliases problem,** and **complexity 5, the superset columns problem**. This action also reduces combinatorial explosion on wide tables.,

The following code shows a sample implementation to shape validation and column alignment in `nl2sql_custom_metric.py`:

code\_block
:   <ListValue: [StructValue([('code', 'def evaluate(\r\n self, gold: list[dict[str, Any]], pred: list[dict[str, Any]], allow\_superset: bool = True\r\n ) -> tuple[bool, str]:\r\n if not gold and not pred:\r\n return True, "Both result sets are empty."\r\n if not gold or not pred or len(gold) != len(pred):\r\n return False, f"Row count mismatch: expected {len(gold)}, got {len(pred)}."\r\n\r\n gold\_cols, pred\_cols = list(gold[0].keys()), list(pred[0].keys())\r\n k, m = len(gold\_cols), len(pred\_cols)\r\n if (not allow\_superset and m != k) or (allow\_superset and m < k):\r\n return False, f"Column count mismatch: required {k}, got {m}."\r\n\r\n g\_mat = [[self.\_norm(row.get(c)) for c in gold\_cols] for row in gold]\r\n p\_mat = [[self.\_norm(row.get(c)) for c in pred\_cols] for row in pred]\r\n g\_cnts = [collections.Counter(r[c] for r in g\_mat) for c in range(k)]\r\n p\_cnts = [collections.Counter(r[c] for r in p\_mat) for c in range(m)]\r\n\r\n candidates = [[p for p, pc in enumerate(p\_cnts) if pc == gc] for gc in g\_cnts]\r\n if not all(candidates):\r\n return False, "Column value distributions do not match."'), ('language', 'lang-py'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382de650>)])]>

### **3. One-to-one column mapping and row hashing**

Matching individual column value counts is necessary but not sufficient, because values across columns must also stay aligned in each row. To resolve **complexity 2, the column permutations problem,** and **complexity 3, arbitrary row sorting**, iterate over valid one-to-one column mappings (`len(set(mapping)) == k`) from your pre-filtered candidates and compare the projected rows as unordered tuple counters (`collections.Counter`):

The following code shows a sample implementation to configure one-to-one column mapping and row hashing in `nl2sql_custom_metric.py`:

code\_block
:   <ListValue: [StructValue([('code', 'gold\_counter = collections.Counter(tuple(r) for r in g\_mat)\r\n for mapping in itertools.product(\*candidates):\r\n if len(set(mapping)) == k:\r\n if collections.Counter(tuple(r[i] for i in mapping) for r in p\_mat) == gold\_counter:\r\n return True, f"Matches via {[pred\_cols[i] for i in mapping]}"\r\n return False, "Row tuples do not align across any column mapping."'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382dff10>)])]>

### **4. Wrap the evaluator as an ADK custom metric**

To prepare the `SemanticSQLEvaluator` class into ADK, use the `_extract_rows` function and the `semantic_sql_result_match` function.

The `_extract_rows` function helps to ensure the `final_response` field is free of natural-language prose by performing the following actions:

1. Use ADK's `get_all_tool_responses(inv.intermediate_data)` helper function to retrieve tool responses from intermediate data.
2. To grade the final SQL execute, iterate across the tool responses in reverse.
3. Return each "rows" list that is returned by the agent's `execute_sql_query` tool. This result helps to ensure the `final_response` field is free of natural-language prose.

The `semantic_sql_result_match` function checks the score and sets `EvalStatus`. If `score == 1.0`, then `EvalStatus` is set to PASSED. ADK sets the `eval_metric.threshold = None` before it invokes a custom metric and uses the returned `EvalStatus`.

The following code shows a sample implementation to wrap the evaluator as an ADK custom metric in `nl2sql_custom_metric.py`:

code\_block
:   <ListValue: [StructValue([('code', 'def \_extract\_rows(inv: Invocation) -> list[dict[str, Any]]:\r\n for resp in reversed(get\_all\_tool\_responses(inv.intermediate\_data)):\r\n if resp.name == "execute\_sql\_query" and resp.response:\r\n return resp.response.get("rows", [])\r\n return []\r\n\r\ndef semantic\_sql\_result\_match(\r\n eval\_metric: EvalMetric,\r\n actual\_invocations: list[Invocation],\r\n expected\_invocations: list[Invocation] | None = None,\r\n conversation\_scenario: ConversationScenario | None = None,\r\n) -> EvaluationResult:\r\n """ADK custom metric entry point registered via custom\_metrics in eval\_config.json."""\r\n del eval\_metric, conversation\_scenario\r\n evaluator = SemanticSQLEvaluator(precision=4)\r\n results = []\r\n for actual, expected in zip(actual\_invocations, expected\_invocations or []):\r\n matched, \_ = evaluator.evaluate(\_extract\_rows(expected), \_extract\_rows(actual))\r\n score = 1.0 if matched else 0.0\r\n status = EvalStatus.PASSED if score == 1.0 else EvalStatus.FAILED\r\n results.append(PerInvocationResult(actual\_invocation=actual, expected\_invocation=expected, score=score, eval\_status=status))\r\n if not results:\r\n return EvaluationResult()\r\n overall = sum(r.score for r in results) / len(results)\r\n return EvaluationResult(overall\_score=overall, overall\_eval\_status=EvalStatus.PASSED if overall == 1.0 else EvalStatus.FAILED, per\_invocation\_results=results)'), ('language', 'lang-py'), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382dca50>)])]>

### **5. Register the custom metric**

To register the `semantic_sql_result_match` metric inside your `eval_config.json` file, include the `tool_trajectory_avg_score` criteria and `rubric_based_final_response_quality_v1` rubric. The `tool_trajectory_avg_score` criteria includes the `"ignore_args": true` to help ensure ADK verifies that `execute_sql_query` is called without requiring identical SQL text. The `rubric_based_final_response_quality_v1` includes the judge AI model and rubric id and content:

The following code shows a sample implementation to register the custom metric in `eval_config.json`:

code\_block
:   <ListValue: [StructValue([('code', '{\r\n "criteria": {\r\n "tool\_trajectory\_avg\_score": {\r\n "threshold": 1.0,\r\n "match\_type": "IN\_ORDER",\r\n "ignore\_args": true\r\n },\r\n "semantic\_sql\_result\_match": 1.0,\r\n "rubric\_based\_final\_response\_quality\_v1": {\r\n "threshold": 0.8,\r\n "judge\_model\_options": {\r\n "judge\_model": "gemini-2.5-flash"\r\n },\r\n "rubrics": [\r\n {\r\n "rubric\_id": "accurate\_and\_helpful\_summary",\r\n "rubric\_content": {\r\n "text\_property": "The response accurately summarizes the returned SQL rows, and any extra columns provide relevant user context."\r\n }\r\n }\r\n ]\r\n }\r\n },\r\n "custom\_metrics": {\r\n "semantic\_sql\_result\_match": {\r\n "code\_config": {\r\n "name": "nl2sql\_custom\_metric.semantic\_sql\_result\_match"\r\n },\r\n "description": "Evaluates semantic equivalence between gold and predicted SQL result sets."\r\n }\r\n }\r\n}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382de8d0>)])]>

In your evaluation set file (`nl2sql.evalset.json`), each test case records the user prompt, the expected `execute_sql_query` tool call and its gold-standard `tool_responses` rows, and the reference natural-language answer.

The following code shows a sample implementation to define your evaluation set in `nl2sql.evalset.json`:

code\_block
:   <ListValue: [StructValue([('code', '{\r\n "eval\_set\_id": "nl2sql\_eval\_suite",\r\n "eval\_cases": [\r\n {\r\n "eval\_id": "sales\_revenue\_na\_alias\_case",\r\n "conversation": [\r\n {\r\n "invocation\_id": "turn-1",\r\n "user\_content": {\r\n "parts": [{"text": "Show product sales revenue for FY25 in the NA region."}],\r\n "role": "user"\r\n },\r\n "final\_response": {\r\n "parts": [{"text": "In NA for FY25, Photon Blaster generated $150,000 and Gravity Boots generated $220,000."}],\r\n "role": "model"\r\n },\r\n "intermediate\_data": {\r\n "tool\_uses": [\r\n {\r\n "id": "call-1",\r\n "name": "execute\_sql\_query",\r\n "args": {"sql": "SELECT prod\_name, prod\_sale\_rev\_fy25 FROM sales WHERE region = \'NA\';"}\r\n }\r\n ],\r\n "tool\_responses": [\r\n {\r\n "id": "call-1",\r\n "name": "execute\_sql\_query",\r\n "response": {\r\n "rows": [\r\n {"prod\_name": "Photon Blaster", "prod\_sale\_rev\_fy25": 150000},\r\n {"prod\_name": "Gravity Boots", "prod\_sale\_rev\_fy25": 220000}\r\n ]\r\n }\r\n }\r\n ]\r\n }\r\n }\r\n ]\r\n }\r\n ]\r\n}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382df9d0>)])]>

### **6. Run the custom metric in ADK**

Assuming that your ADK agent module (my\_nl2sql\_agent) exposes an `execute_sql_query(sql: str) -> dict` tool that returns a`{"rows": [...]}`, you can run the complete three-layer evaluation suite from your terminal by using the `adk eval` CLI command.

code\_block
:   <ListValue: [StructValue([('code', 'PYTHONPATH=. adk eval my\_nl2sql\_agent nl2sql.evalset.json \\\r\n --config\_file\_path eval\_config.json \\\r\n --print\_detailed\_results'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7ff4382ded90>)])]>

## **Next steps**

Ready to test your own data agent? Install [Agent Development Kit (ADK)](https://adk.dev/), register the `semantic_sql_result_match` custom metric in your `eval_config.json` file. Explore the [ADK Custom Metrics documentation](https://adk.dev/evaluate/custom_metrics/) and [evaluation samples on GitHub](https://github.com/google/adk-python/tree/main/contributing/samples/evaluation) to start running evaluations today.
