---
title: "From borderless data to borderless context: context engineering for cross-cloud agents"
source: "Google Cloud Blog"
category: "技术工程"
score: 74
published: "2026-12-02T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context/"
tags: ["上下文工程", "Knowledge Catalog", "Gemini Enterprise"]
---

# From borderless data to borderless context: context engineering for cross-cloud agents

Google Cloud 演示如何将 Snowflake、Databricks 语义模型导入 Knowledge Catalog，为跨云 Agent 提供业务上下文。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context/)

## 内容

In our previous post, [Cross-cloud conversational analytics made simple with open standards](https://cloud.google.com/blog/products/data-analytics/cross-cloud-conversational-analytics-with-borderless-lakehouse), we showed how Google Cloud's borderless Lakehouse lets you query Snowflake, Databricks and AWS Glue data in place from BigQuery. Once the data is reachable, the next step is to make sure that AI agents answer questions the same way your business does.

We see that in many organizations, each team or domain defines its key metrics in the tools it already uses. In our example, the finance team defines revenue in a Snowflake semantic view, and the marketing team defines loyalty tiers in a Databricks metric view. An agent that can query the tables but can't see these definitions has to decide on its own what "revenue" means, and it can pick the wrong definition.

In this post, we import both semantic models into Knowledge Catalog, add a context set that links them to their Lakehouse tables and says how the two systems connect, and then ask Gemini Enterprise the same question without and with that context. As figure 1 shows, the agent looks up the business context through the [Knowledge Catalog integration](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-knowledge-catalog) (Preview) in Gemini Enterprise and then queries the data through BigQuery.

![Fig 1](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_1.max-1000x1000.png)

Figure 1: The borderless Lakehouse provides the data, and Knowledge Catalog provides the business context, to a Gemini Enterprise agent.

**Before you begin:** This post uses federated Iceberg tables, set up the same way as in our [cross-cloud post](https://cloud.google.com/blog/products/data-analytics/cross-cloud-conversational-analytics-with-borderless-lakehouse). We ran all the steps as a project owner. For the required APIs and roles, see the [Snowflake](https://docs.cloud.google.com/knowledge-catalog/docs/snowflake-horizon-transfer#before-you-begin) and [Databricks](https://docs.cloud.google.com/knowledge-catalog/docs/databricks-unity-transfer#before-you-begin) connector guides, [Manage context sets](https://docs.cloud.google.com/knowledge-catalog/docs/manage-context-sets) and, for Gemini Enterprise, [Connect to BigQuery](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-bigquery#bq-prereqs).

## **Two teams, two definitions**

Our example company, Cymbal Shop, is a fictional online store. It keeps orders and customers in Snowflake, and loyalty members and app visits in Databricks. The sample data and setup scripts are in the [lakehouse-solutions repository on GitHub](https://github.com/GoogleCloudPlatform/lakehouse-solutions/tree/main/solutions/cross-cloud-semantic-context). 

Finance defines revenue in a Snowflake semantic view. Revenue, also called net sales, counts completed orders only:

code\_block
:   <ListValue: [StructValue([('code', "-- Excerpt from the Snowflake semantic view SF\_RETAIL\_DB.SHOP.FINANCE\_SALES\r\nMETRICS (\r\n orders.net\_sales AS SUM(CASE WHEN status = 'COMPLETED' THEN order\_amount ELSE 0 END)\r\n WITH SYNONYMS = ('total sales', 'spend', 'revenue')\r\n COMMENT = 'Net sales in USD. Completed orders only, returned orders are excluded'\r\n)"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd82b4672d0>)])]>

Marketing defines loyalty tiers in a Databricks metric view. Customers who aren't loyalty members have no tier:

code\_block
:   <ListValue: [StructValue([('code', '# Excerpt from the Databricks metric view dbx\_retail\_db.shop.customer\_engagement\r\njoins:\r\n\r\n - name: member\r\n source: dbx\_retail\_db.shop.loyalty\_members\r\n on: source.customer\_id = member.customer\_id\r\ndimensions:\r\n\r\n - name: loyalty\_tier\r\n expr: member.loyalty\_tier\r\n comment: Gold, Silver or Bronze. Null for customers who are not members'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd82be2f510>)])]>

The full definitions are in the [GitHub repository](https://github.com/GoogleCloudPlatform/lakehouse-solutions/tree/main/solutions/cross-cloud-semantic-context). 

## **Import the semantic models into Knowledge Catalog**

Knowledge Catalog's built-in connectors import Snowflake semantic views and Databricks metric views. Each connector runs as a BigQuery Data Transfer Service job and writes the metadata to a Knowledge Catalog entry group:

1. In Snowflake and Databricks, create a read-only identity for the connector. The grants are in the [GitHub repository](https://github.com/GoogleCloudPlatform/lakehouse-solutions/tree/main/solutions/cross-cloud-semantic-context).
2. In the Google Cloud console, go to **Knowledge Catalog**. In the **Manage** section, click **Connectors**, click **Add connection**, and select **Snowflake Horizon**.
3. Enter the connection details, browse to the database, and create a new entry group. We named ours `snowflake_horizon`.
4. Choose a schedule, or run the job on demand.
5. Repeat the steps with the **Databricks Unity Catalog** card and an entry group named `databricks_unity`.

![Fig 2](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_2_DV1EHH5.max-1000x1000.png)

Figure 2: The imported FINANCE\_SALES semantic view in Knowledge Catalog

Each run imports the semantic models with their formulas, descriptions, synonyms and relationships, and links them to their source tables. The imported models still use their source table names, such as SF\_RETAIL\_DB.SHOP.ORDERS, while the agent queries the same table in BigQuery as my-lakehouse-project.sf\_retail\_db.SHOP.ORDERS. Neither model says that customer\_id links Snowflake customers to Databricks loyalty members. In the next step, we add both of these to a context set.

## **Build the context set**

A [context set](https://docs.cloud.google.com/knowledge-catalog/docs/context-sets) (Preview) is a Knowledge Catalog entry group that holds the context an agent should use for a domain. You can create one in **Knowledge Studio** (Preview) under **Context sets**, where enrichment tasks propose entries for a data steward to approve.

We wanted our context set to link to the imported models rather than copy them, so we added the entries through the Knowledge Catalog API. Our context set has a root document and two folders:

* **Semantic models:** one document for each model, linked to the imported model and to its Lakehouse tables.
* **Business rules:** one document that says how customers relate across the two systems, linked to the `ORDERS`, `CUSTOMERS` and `loyalty_members` tables.

![Fig 3](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_3.max-1000x1000.png)

Figure 3: The Cymbal Shop context set and its links. (Graph)

![Fig 4](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_4.max-1000x1000.png)

Figure 4: The Cymbal Shop context set and its links. (Folder structure)

Agents find this context through Knowledge Catalog search, which builds on Google Search technology: it combines semantic and keyword matching, and re-ranks results with machine learning. When the agent looks up a model document, Knowledge Catalog returns the model's metrics, including their formulas and synonyms, and the linked Lakehouse tables with their BigQuery names and schemas.

A [script in the GitHub repository](https://github.com/GoogleCloudPlatform/lakehouse-solutions/blob/main/solutions/cross-cloud-semantic-context/provisioning-automation/knowledge-catalog/build_context_set.sh) creates the context set, all of its documents and all nine links.

## **Ask Gemini Enterprise, without and with context**

We connected Gemini Enterprise to BigQuery in federated query mode (Preview), which turns on the Knowledge Catalog integration automatically. We also added one sentence to the assistant instructions. In your Gemini Enterprise app, click **Configurations**, select the **Assistant** tab, select **Customize** under **Additional LLM system instructions**, enter the following sentence, and click **Save and publish** (see [Configure the assistant](https://docs.cloud.google.com/gemini/enterprise/docs/configure-assistant)):

Before writing SQL, look up the source semantic model's own catalog entry (Snowflake or Databricks), not just the summary attached to the context set, and use its relationships and metric definitions.

Then we asked the same question twice: **"What was our revenue by loyalty tier?"**

**Without context.** First, we turned off **Enable Knowledge Catalog** on the same **Assistant** tab. The agent could still query the tables, but it couldn't see any business definitions. It found the orders and loyalty tables and joined them, but it had to guess what revenue meant. It reported two figures: revenue from completed orders, and a "net revenue" that subtracted returned orders a second time.

![Fig 5](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_5.max-1000x1000.png)

Figure 5: The answer without business context: two revenue figures, one of them wrong.

**With context.** Then we turned the integration back on. The agent reported one revenue figure per tier. It also said where the definitions came from: the `NET_SALES` metric in the Snowflake semantic view, the loyalty tier in the Databricks metric view, and `customer_id` as the key between the two systems.

![Fig 6a](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_6a.max-1000x1000.png)

![Fig 6b](https://storage.googleapis.com/gweb-cloudblog-publish/images/Fig_6b_boaeg2c.max-1000x1000.png)

Figure 6: The answer with the semantic models and the context set: one revenue figure per tier, with its sources.

## **Additional considerations**

* **Recreate the definitions as BigQuery measures for deterministic SQL**: As an extra step, you can recreate the Snowflake and Databricks definitions as [BigQuery measures](https://docs.cloud.google.com/bigquery/docs/graph-measures) on a property graph. The graph can be built on native BigQuery tables and on "Lakehouse Iceberg REST catalog tables" ([Schema overview](https://docs.cloud.google.com/bigquery/docs/graph-schema-overview)), such as the federated tables in this post. Queries then reuse the stored measure instead of rewriting its formula, and BigQuery adds graphs to the Knowledge Catalog automatically.
* **Put other cross-system rules in context set documents:** For example, describe your fiscal calendar, or which system is the source of truth for each metric.
* **Control what the agent can see:** Gemini Enterprise searches Knowledge Catalog with each user's own credentials. Grant access to the context set and its tables only to the groups that should use them.

## **Next steps**

In this post, we imported a Snowflake semantic view and a Databricks metric view into Knowledge Catalog, linked them to their Lakehouse tables in a context set, and added one document that connects the two systems. Without that context, the agent invented its own definition of revenue. With it, the agent used Finance's definition and Marketing's loyalty tiers, and returned the number the business reports.

To try it, follow the [step-by-step lab](https://github.com/GoogleCloudPlatform/lakehouse-solutions/blob/main/solutions/cross-cloud-semantic-context/lab-manuals/manual.md) in the lakehouse-solutions repository, and see [Manage context sets](https://docs.cloud.google.com/knowledge-catalog/docs/manage-context-sets). If you're new to cross-cloud federation, start with our [borderless Lakehouse post](https://cloud.google.com/blog/products/data-analytics/cross-cloud-conversational-analytics-with-borderless-lakehouse). To discuss this approach for your own data, contact your Google Cloud account team or customer engineer.
