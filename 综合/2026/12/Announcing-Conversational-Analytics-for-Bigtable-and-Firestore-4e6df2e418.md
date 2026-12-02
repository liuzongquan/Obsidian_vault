---
title: "Announcing Conversational Analytics for Bigtable and Firestore"
source: "Google Cloud Blog"
category: "综合"
score: 74
published: "2026-12-03T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/databases/conversational-analytics-for-bigtable--firestore-on-google-cloud/"
tags: ["Conversational Analytics", "Bigtable", "Firestore"]
---

# Announcing Conversational Analytics for Bigtable and Firestore

谷歌云把对话式分析预览扩展到Bigtable与Firestore，支持自然语言查询NoSQL数据并开放API。

[阅读原文](https://cloud.google.com/blog/products/databases/conversational-analytics-for-bigtable--firestore-on-google-cloud/)

## 内容

Modern AI workflows demand instant access to operational data. Earlier this year, Google Cloud announced [Conversational Analytics in Google Data Cloud](https://cloud.google.com/blog/products/data-analytics/conversational-analytics-in-google-data-cloud-in-q326), bringing autonomous data agents and natural language exploration to **AlloyDB for PostgreSQL**, **BigQuery**, **Cloud SQL** (MySQL and PostgreSQL), **Looker,** and **Spanner**.

Today, we are expanding conversational analytics to Google's cloud-native, non-relational database services: [**Bigtable**](https://cloud.google.com/bigtable) and [**Firestore**](https://cloud.google.com/products/firestore).

Available in preview for **Bigtable** and **Firestore**, the [**Conversational Analytics**](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) interface and [**API**](https://docs.cloud.google.com/gemini/data-agents/querydata/sql-postgres/data-agent-overview) empower teams to speak directly  with operational data using natural language. Business analysts can ask ad-hoc questions without writing code, and developers can embed autonomous data agents into customer-facing applications through the [Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview) and Model Context Protocol (MCP) integrations.

## **Bridging natural language to NoSQL**

Historically, querying non-relational databases required deep knowledge of specialized APIs, column families, or nested key-value document paths. Over the past two years, Google Cloud systematically eliminated these developer barriers by modernizing database query layers including:

* **Bigtable with SQL:** Bigtable is a NoSQL database in the “not only SQL” sense. It supports [GoogleSQL](https://docs.cloud.google.com/bigtable/docs/googlesql-overview), allowing developers to execute rich declarative queries, filters, and aggregations directly across massive databases.
* **Firestore with MongoDB Compatibility:** Firestore Enterprise includes native [MongoDB wire protocol compatibility](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/overview), unlocking MongoDB Query Language (MQL) pipelines. Crucially, the **same Firestore database** is concurrently accessible via MongoDB wire-compatible drivers and native Firestore client SDKs—requiring no split setups.

Conversational Analytics can now tap directly into these dialects using the same core engine that can automatically translate conversational questions into high-accuracy database queries across various query languages.

| **Service** | **Supported Edition** | **Generated Dialect** |
| --- | --- | --- |
| AlloyDB | Standard / Enterprise | PostgreSQL |
| **Bigtable** | Enterprise / Enterprise Plus | GoogleSQL |
| BigQuery | Standard / Enterprise / Enterprise Plus | GoogleSQL |
| Cloud SQL | Enterprise / Enterprise Plus | MySQL / PostgreSQL |
| **Firestore** | Enterprise | MongoDB Query Language (MQL) |
| Spanner | Standard / Enterprise | GoogleSQL / PostgreSQL |

## **What Conversational Analytics delivers**

Conversational Analytics is built on top of the same trusted enterprise foundations introduced across the Google Data Cloud ecosystem. This includes: 

### **1. Instant natural language to query translation**

Our API allows developers to submit natural language prompts and receive syntactically verified, read-only database queries alongside synthesized answers and execution explanations.

code\_block
:   <ListValue: [StructValue([('code', 'POST https://geminidataanalytics.googleapis.com/v1beta/projects/my-project/locations/us-central1:queryData\r\n{\r\n "prompt": "Show the top 5 customers with the highest transaction volume in the last 24 hours",\r\n "context": {\r\n "datasourceReferences": {\r\n "bigtableReference": {\r\n "databaseReference": {\r\n "projectId": "my-project",\r\n "instanceId": "prod-instance",\r\n "tableIds": ["customer\_transactions"]\r\n }\r\n }\r\n }\r\n },\r\n "generationOptions": {\r\n "generateQueryResult": true,\r\n "generateNaturalLanguageAnswer": true,\r\n "generateExplanation": true\r\n }\r\n}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd57e7c6590>)])]>

### **2. Context engineering for high precision**

LLM-generated code often stumbles on ambiguous domain terminology. Conversational Analytics addresses this with:

* **Verified Queries:** Anchor domain-specific metrics by providing golden query templates.
* **Data Facets and Glossaries:** Map business terminology (e.g., "high value order") to precise fields and condition rules.
* **Automated Value Linking:** Ground queries in real collection values on the fly to eliminate hallucinations.

### **3. Strict read-only safety and ephemeral processing**

All queries generated by Conversational Analytics for operational databases run in strict read-only mode. Mutation calls (insert, update, delete, drop) can be generated but are not automatically executed. Users are expected to inspect and run generated DML statements manually. Furthermore, query generation is entirely ephemeral: natural language tokens are processed in real time without storing proprietary customer data, strictly adhering to Google Cloud's enterprise privacy boundaries.

[Conversational Analytics for Bigtable: Live NoSQL triage to action in under 5 minutes](https://youtube.com/watch?v=pXzSliUZVS8)

## **Remote Model Context Protocol servers**

Connecting foundation models to operational databases requires standardized protocols. Beyond Conversational Analytics, Bigtable and Firestore offer deep integration with agentic ecosystems through official, fully managed remote **Model Context Protocol (MCP)** endpoints.

### **Managed Bigtable MCP servers**

Developers can point agentic tools (such as Claude Desktop, Gemini, or custom orchestrators) directly to Bigtable’s remote MCP servers like:

* **Data Operations (**[**bigtable.googleapis.com/mcp**](https://docs.cloud.google.com/bigtable/docs/reference/data/mcp)**):** Exposes execute\_sql to let agents query operational data using declarative GoogleSQL.
* **Administrative Fleet Management (**[**bigtableadmin.googleapis.com/mcp**](https://docs.cloud.google.com/bigtable/docs/reference/admin/mcp)**):** Allows operational agents to manage tables, logical views and instances and monitor hot tablets.
* **Database Insights (**[**databaseinsights.googleapis.com/mcp**](https://docs.cloud.google.com/bigtable/docs/reference/admin/mcp/databaseinsights/mcp)**):** Enables agentic health monitoring by retrieving real-time Google Cloud Monitoring telemetry via get\_system\_metrics tool by issuing PromQL queries.

### **Managed Firestore Model Context Protocol servers**

The [Firestore MCP Server](https://docs.cloud.google.com/firestore/native/docs/use-firestore-mcp) (**firestore.googleapis.com/mcp**) exposes comprehensive tool sets for document database workflows like:

* **Document and Collection Operations:** Tools such as add\_document, get\_document, update\_document, and list\_collections allow agents to manage live operational documents.
* **Operational Control:** Agents manage databases, indexes and automate disaster recovery schedules.

But there is a lot more to Firestore and Bigtable than conversational analytics support when it comes to agents. Both systems provide crucial capabilities whether you’re building infrastructure for agents or developing applications using agents. 

## **Firestore: Serverless database for the vibe-coding era**

Firestore has been a developer favorite for many years and the go-to destination for creating new apps and experimenting with new ideas. AI-assisted coding only takes this up a notch and allows developers to bring even more ideas to life. Over 2.5 million active, live Firestore databases have been created by agents.  The top two reasons why Firestore works really well for agentic development are:

* **Serverless Billing and Generous Free Tier:** Developers can prototype and iterate immediately without provisioning clusters or incurring minimum instance fees. It takes only milliseconds to provision a new Firestore database.
* **Flexible Document Model:** Agents frequently generate polymorphic JSON payloads, dynamic tool parameters, and evolving conversational histories. Firestore accommodates arbitrary document structures on the fly, eliminating costly relational schema migrations.

Firestore is natively integrated into **Google AI Studio,** [**Genkit**](https://genkit.dev/docs/js/durable-streaming/) **and** [**Agent Development Kit**](https://adk.dev/integrations/firestore-session-service/) **(ADK)** to further simplify agentic development.

## **Bigtable: The core infrastructure for scaled AI**

AI architectures extend far beyond conversational prompts. Modern agent systems require high-volume data backbones capable of ingesting high-frequency streams without breaking latency budgets.

Bigtable serves as foundational infrastructure for the below mission-critical agentic workloads:

* **Web Crawling and Extraction:** Massive-scale document and embedding ingest pipelines with linear write scalability, key for agent grounding and LLM training.
* **Prompt and Chat Session State:** Low-latency persistent session memory for multi-agent chains and swarm architectures with in-memory tier for sub-millisecond access during live sessions.
* **Agentic Observability and Telemetry:** Ingestion of millions of tool execution traces, token consumption counters, and high-frequency operational logs.

![image1](https://storage.googleapis.com/gweb-cloudblog-publish/images/image1_vTGj8me.max-1000x1000.png)

When millions of agents run concurrent analytical queries over operational data, they risk degrading user-facing latency. Bigtable eliminates this conflict with Data Boost. [Data Boost](https://docs.cloud.google.com/bigtable/docs/data-boost-overview) provides fully managed, isolated compute resources to execute analytical queries where the agent queries directly against the underlying storage layer, shielding operational transactional workloads from performance dips.

Additionally, Bigtable enables users to build highly performant, scalable solutions for real-time analytics by leveraging [continuous materialized views](https://docs.cloud.google.com/bigtable/docs/continuous-materialized-views) and [distributed counters](https://cloud.google.com/blog/products/databases/distributed-counting-with-bigtable) to create powerful, incrementally-maintained, multidimensional cubes for immediate summary statistics. This allows you to track critical metrics, such as daily active users, using space-efficient HyperLogLog (HLL) sketches or aggregations like hourly averages, daily totals or 15-minute peaks. By pre-computing these statistics, your  agents gain instant access to a "golden source" of verified, up-to-date metrics that can be queried millions of times per second with sub-millisecond responsiveness.

## **Proven at scale: Customer success**

Industry leaders use Bigtable and Firestore to anchor their most demanding generative AI and application platforms including:

* [Anthropic](https://www.youtube.com/watch?v=UaI1ABXQ4-M) sharing at Google Cloud Next ‘26 how it uses Bigtable to help secure Claude.
* Supporting AI-assisted developer experiences in [FlutterFlow](https://cloud.google.com/customers/flutterflow) Studio and other [agentic coding](https://cloud.google.com/customers/augment) platforms to empower millions of builders assembling reactive web and mobile applications.
* Powering AI [marketing](https://cloud.google.com/blog/products/databases/highlevel-migrates-workloads-to-firestore),[speech-to-text platforms](https://cloud.google.com/customers/assemblyai), and [conversational experiences](https://cloud.google.com/customers/classeditori).

## **Get started today**

Conversational Analytics for Bigtable and Firestore Enterprise are available in Public Preview. Bring conversational intelligence directly to your non-relational database to democratize real-time insights:

1. **Enable the API:** Activate the Conversational Analytics API in your Google Cloud project.
2. **Enrich your data:** Fine tune ([Bigtable](https://docs.cloud.google.com/gemini/data-agents/querydata/bigtable/build-context-sets), [Firestore](https://docs.cloud.google.com/gemini/data-agents/querydata/firestore-mongodb-compatibility/build-context-sets)) for high accuracy
3. **Explore in Cloud Console:** Open **Bigtable Studio** or **Firestore Studio** to test natural language prompts against your tables and collections.
4. **Embed into your Conversational Applications:** Use our [API](https://docs.cloud.google.com/gemini/data-agents/reference/rest/v1beta/projects.locations/queryData) to programmatically access natural language query capabilities in your application
5. **Learn how to integrate with Agentic Frameworks:** Connect your agents using the [Bigtable MCP Guide](https://docs.cloud.google.com/bigtable/docs/use-bigtable-mcp) and the [Firestore MCP Documentation](https://docs.cloud.google.com/firestore/native/docs/use-firestore-mcp).
