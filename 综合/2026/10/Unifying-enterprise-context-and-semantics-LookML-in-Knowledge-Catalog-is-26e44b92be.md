---
title: "Unifying enterprise context and semantics: LookML in Knowledge Catalog is now GA"
source: "Google Cloud Blog"
category: "综合"
score: 74
published: "2026-10-27T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/business-intelligence/lookml-metadata-indexing-in-knowledge-catalog-is-now-ga/"
tags: ["LookML", "Knowledge Catalog", "语义层"]
---

# Unifying enterprise context and semantics: LookML in Knowledge Catalog is now GA

Google Cloud 宣布 Knowledge Catalog 中 LookML 语义索引正式 GA，为 AI Agent 提供确定性的业务指标语义。

[阅读原文](https://cloud.google.com/blog/products/business-intelligence/lookml-metadata-indexing-in-knowledge-catalog-is-now-ga/)

## 内容

As enterprises go from experimental AI agent prototypes to using them in production, data teams are realizing that *access* to data is not the same as *understanding* that data. To help bridge that gap, today, we are announcing the general availability (GA) of LookML semantic language indexing in Knowledge Catalog for [Looker Core on Google Cloud](https://cloud.google.com/looker).

To answer a complex business question accurately, an AI agent needs context — table schemas, data lineage, governance policies, business definitions, etc.. However, context is not a monolith; knowing where data lives is very different from knowing how to calculate metrics with it. In the enterprise, teams often conflate broad organizational context (usually in the form of metadata from structured and unstructured documents) with deterministic business semantics (the exact SQL formulas, join paths, and filtering rules that define metrics like net revenue or churn), assuming that a single data catalog or a business intelligence (BI) tool handling both enterprise-wide asset discovery and precise metric calculation.

In reality, no one tool can carry the entire load for agentic AI, as enterprise agents require both organizational context and deterministic business semantics. In Google Cloud environments, those are provided by Knowledge Catalog and LookML:

* **Broad enterprise context with Knowledge Catalog:** Agents need a unified context graph that aggregates metadata across structured tables and unstructured documents. Through Knowledge Catalog, agents discover assets, inspect data quality, trace end-to-end lineage, respect column-level privacy tags, and surface corporate policy documents. The context graph tells an agent what data exists, how it is governed, and how it is connected.
* **Deterministic mathematical semantics with LookML:** What a catalog does not author on its own is how the numbers are computed. Describing a table is not the same as defining how tables join or how metrics are calculated. Looker's modeling language, LookML, encodes production-tested semantic logic — multi-grain join protections, conditional filters, and exact KPI formulas — so agents don't guess SQL math at runtime.

With this native integration, the LookML business logic that powers your trusted BI reporting is automatically indexed into Knowledge Catalog — giving Gemini Enterprise and custom AI agents both enterprise-wide discovery and deterministic BI semantics.

### **Why a context graph needs deterministic semantics**

When an LLM agent connects directly to raw database tables — even when armed with basic table descriptions or a business glossary — it still has to infer mathematical relationships on the fly. Without explicit semantic rules, agents routinely fall into two traps:

1. **Metric definition drift:** Standard text-to-SQL agents can invent conflicting formulas for foundational KPIs like net revenue or customer acquisition cost, failing to apply domain-specific accounting rules (such as recognizing revenue only when *order\_status = 'Complete'* or prorating annual contracts across active service days).
2. **Naive join fan-outs:** Complex schemas often contain one-to-many (1:N) and zero-to-many (0:N) relationships across invoices, line items, and refunds. Without pre-modeled join relationships and symmetric aggregation rules, agent-generated SQL can multiply rows and inflate financial totals.

Knowledge Catalog and Looker solve this together, enabling you to model once in LookML and access those semantics everywhere across Google Cloud's AI ecosystem. Knowledge Catalog enforces semantic math when that logic is defined in a semantic modeling tool; LookML provides a mature, production-proven language for defining those exact mathematical relationships.

### **What's new: LookML in Knowledge Catalog**

Previously, catalog integrations only captured shallow, file-level pointers and basic dashboard inventories. With this release, LookML's deterministic semantics become a first-class layer in the Knowledge Catalog context graph. An agent that finds a metric in the graph now also finds its exact definition, its join path, and its lineage back to source tables — in the same place, under the same governance. Synchronization is always on by default with no action required from end users, and with live sync, any update pushed to production LookML is reflected in Knowledge Catalog in near-real-time so agents operate on the freshest business logic.

Because this metadata is indexed directly into Knowledge Catalog by default, it is [immediately available to Gemini Enterprise](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-knowledge-catalog#configure-knowledge-catalog), without custom agent code or separate catalog data stores. When connected to Knowledge Catalog, Gemini Enterprise uses built-in read-only skills and hybrid search to look up technical schemas, business glossaries, and indexed LookML logic in a single step, passing that rich context directly to your federated BigQuery connector to generate accurate SQL. (For developers building custom agents, the same context bundles are also accessible via the LookupContext API.)

Knowledge Catalog now captures and links the following entity levels across Looker Core on Google Cloud:

* **LookML models (looker-model):** Captures descriptive metadata, database connection routing, include hierarchies, data validation tests (assert), and parent-child EntryLinks mapping models to their associated Explores, Views, and LookML dashboards.
* **LookML Explores (looker-explore):** Indexes full relational join logic (type, sql\_on, relationship cardinality such as many\_to\_one fan-out protection, foreign\_key, required\_joins, and sql\_where) as Schema-Join relationships. It also captures mandatory filter guardrails (always\_filter, access\_filter), inherited dimensions and measures, and predefined **starter queries** that help agents and analysts overcome the cold-start problem.
* **LookML Views and fields (looker-view):** Extracts column-level compiled LookML SQL expressions (for example, ${total\_revenue} / NULLIF(${count}, 0)), primary keys, dimension group timeframes, field synonyms, and derived table transformation logic (including SQL and native derived tables, partition keys, and cluster keys).
* **Dashboards, Looks, and tiles (looker-dashboard, looker-dashboard-element, looker-look):** Catalogs both UI-created and LookML-defined dashboards and visualization tiles, complete with dashboard filters, chart types, ownership, and usage statistics. Users in Knowledge Catalog are able to see table- and column-level lineage from underlying BigQuery tables all the way to individual dashboard tiles, allowing data engineers to evaluate schema changes proactively, before disruptions occur.

![1 - LookML Indexing in Knowledge Catalog](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/1_-_LookML_Indexing_in_Knowledge_Catalog.gif)

Looker Core on Google Cloud automatically indexes resolved LookML models, Explores, Views, lineage, and dashboards directly into Knowledge Catalog.

### **Three patterns for data agents**

Bringing LookML into Knowledge Catalog gives Gemini Enterprise (and your broader agent ecosystem) a single place to retrieve both broad organizational context and governance from Knowledge Catalog and explicit mathematical relationships and SQL definitions authored in LookML.

To see the impact of combining these two layers in Gemini Enterprise, compare how three architectures handle a complex cross-domain prompt: *"What was our total revenue last fiscal quarter by product category, and which regional promotional policy limits apply?"*

|  |  |  |  |
| --- | --- | --- | --- |
| **Agent architecture** | **System mechanics** | **Data logic and governance resolution** | **User experience and token efficiency** |
| **Pattern 1: Baseline database agent**  **Data warehouse only** | Direct LLM writing raw SQL against warehouse tables with no semantic or catalog context. | Ungoverned and non-deterministic  Has no visibility into data quality, PII tags, or corporate documents, and guesses SQL metric logic blindly — assuming a standard January fiscal calendar, summing uncompleted orders, and exposing restricted customer PII. | Fragile and high-risk  Prone to schema hallucinations, fails on questions requiring unstructured policy context, and burns tokens in multi-turn SQL debugging loops. |
| **Pattern 2: Context-grounded agent**  **Knowledge Catalog without indexed semantics** | Gemini Enterprise or another agent platform uses Knowledge Catalog to look up table descriptions, glossary terms, PII governance aspects, and unstructured policy PDFs, then writes SQL via the warehouse connector. | Context-grounded, but lacks semantic SQL logic   Enforces Knowledge Catalog governance and retrieves unstructured promotional policy rules, but lacks semantic definitions for SQL metrics and table relationships. This approach can miss conditional accounting rules (like order\_status = 'Complete') or cause join fan-outs across multi-grain tables. | Governed discovery, inconsistent math  Solves asset discovery, compliance, and unstructured context, but still suffers from text-to-SQL calculation drift and multi-turn SQL retries. |
| **Pattern 3: Context + semantic-grounded agent**  **Knowledge Catalog + Looker Core on Google Cloud with indexed LookML** | Gemini Enterprise or another agent platform connects to Knowledge Catalog enriched with indexed LookML metadata, automatically retrieving both broad catalog context and LookML join paths and field formulas to ground its SQL generation. | Governed context plus semantic SQL definitions  Enforces Knowledge Catalog PII aspects, retrieves unstructured policy PDFs, and grounds its SQL in LookML's exact mathematical definitions indexed in Knowledge Catalog, applying status = 'Complete', the May–July fiscal calendar, and predefined join conditions across warehouse tables. | Accurate and token-efficient:   Pre-mapped LookML join blueprints and compiled SQL expressions replace guessing, prevent join fan-outs, reduce SQL retry loops, and let the agent point users to relevant Looker dashboards and Explores. |

When you follow pattern 3 and pair Knowledge Catalog with Looker's semantic layer in an enterprise agent workflow, the agent moves from guessing at raw SQL to a governed, two-stage execution flow:

1. **Context and governance discovery in Knowledge Catalog:** Before touching any data, the agent searches Knowledge Catalog, verifies that the thelook\_ecommerce LookML model is gold-certified, checks column-level governance tags, and maps the prompt to exact LookML dimensions and measures, converting natural language into structured business intent.
2. **Deterministic semantic execution:** Rather than having the LLM invent SQL on the fly, the agent grounds its SQL in LookML's exact mathematical definitions indexed in Knowledge Catalog and returns trusted, repeatable figures.

Alongside the answer, the agent returns an interactive *Open in Looker Explore* link with the exact measures and filters pre-populated, letting users slice, dice, and inspect row-level line items in a single click.

![2 - Updated Image with Side By Side](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/2_-_Updated_Image_with_Side_By_Side.gif)

Side-by-side comparison of a baseline agent querying BigQuery directly (left), which guesses at raw SQL and fiscal dates, versus an agent governed by Knowledge Catalog and Looker (right), which applies indexed LookML definitions and returns an interactive "Open in Looker Explore" link.

### **Scaling agents for BI and the enterprise**

A common question from data leaders is: *"If we use Looker Conversational Analytics, when do we use an enterprise agent grounded in Knowledge Catalog?"*

The two experiences are designed for complementary jobs across your organization:

* **Looker Conversational Analytics is your dedicated BI assistant:** When business users are working inside BI workflows and asking questions scoped to a focused set of curated Looker Explores, Conversational Analytics delivers immediate, self-service data exploration and visualization directly within Looker.
* **Knowledge Catalog + Looker powers your enterprise-wide agents:** When users ask questions in Gemini Enterprise across federated Data Cloud sources like BigQuery, they often span structured tables, BI metrics, and unstructured documents. Enabling Knowledge Catalog in Gemini Enterprise gives the assistant built-in skills to dynamically discover relevant semantics across hundreds of LookML models, pass indexed LookML join definitions, metric SQL formulas, and starter queries to the BigQuery connector to prevent join hallucinations, and enforce centralized governance aspects and IAM.

### **Getting started**

Because Looker Core on Google Cloud, Knowledge Catalog, and Gemini Enterprise are natively integrated, you can connect your existing LookML business logic to your enterprise AI assistant in just a few clicks, with no custom agent code required.

To start discovering Looker semantics and grounding your agents:

1. **Confirm first-party metadata indexing is enabled for Looker Core on Google Cloud.** This is enabled by default for new instances, with no additional charge for storing Looker technical metadata. Once enabled, metadata synchronization into Knowledge Catalog is always on by default (across both initial indexing and ongoing live updates). Enable the Cloud Dataplex API and Data Lineage API in your project and grant users the required view roles (roles/dataplex.viewer, roles/looker.schemaViewer, and roles/datalineage.viewer) to have your resolved LookML models, Explores, Views, join paths, and dashboards automatically sync into Knowledge Catalog.
2. **Enable Knowledge Catalog in Gemini Enterprise**. When you attach a BigQuery (or Spanner, Cloud SQL, or AlloyDB) data store in federated query mode to your Gemini Enterprise app, the Knowledge Catalog integration is enabled automatically. You can also turn it on or off at any time in the Google Cloud console by opening your Gemini Enterprise app, navigating to Configurations > Assistant, toggling on Enable Knowledge Catalog, and clicking Save and publish.
3. **Ask questions**. Gemini Enterprise connects to Knowledge Catalog using end-user credentials, meaning users only discover and query data assets they have IAM permission to view (such as roles/bigquery.dataViewer). Behind the scenes, the assistant automatically looks up your indexed LookML definitions, join logic, and starter queries in Knowledge Catalog and passes them to your federated connector to deliver accurate, governed answers.

To dive deeper, read the [Manage Looker Core on Google Cloud with Knowledge Catalog documentation](https://docs.cloud.google.com/knowledge-catalog/docs/manage-looker-core-metadata) and learn how to [Connect to Knowledge Catalog in Gemini Enterprise](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-knowledge-catalog#configure-knowledge-catalog). To build a more customized experience, explore our [hands-on ADK agent codelab on GitHub](https://github.com/haengeunc/kc-looker-codelab).
