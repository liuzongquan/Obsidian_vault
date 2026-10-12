---
title: "Agentic data science with the Data Agent Kit"
source: "Google Cloud Blog"
category: "综合"
score: 78
published: "2026-10-13T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/bringing-you-the-data-agent-kit/"
tags: ["Data Agent Kit", "MCP", "Antigravity IDE"]
---

# Agentic data science with the Data Agent Kit

Google推出Data Agent Kit，通过MCP工具与Skills让编码Agent在IDE内完成数据科学工作流。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/bringing-you-the-data-agent-kit/)

## 内容

Imagine your compliance team notices that payments are taking longer than expected to clear. They suspect fraud, and you’re the data scientist helping figure out which transactions to investigate first. Assembling that shortlist requires ingesting and cleaning raw transaction logs, training a model on past fraud, scoring new records, and scheduling the pipeline to run daily. Here’s how you can build that workflow end to end with an agent, using the Data Agent Kit inside the Antigravity IDE.

### Introducing the Data Agent Kit

[Data Agent Kit](https://cloud.google.com/products/data-agent-kit?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog) helps you work with Google Cloud data through a [plugin for coding agents](https://github.com/GoogleCloudPlatform/data-agent-kit-plugin) or an [extension for Visual Studio Code-based IDEs](https://open-vsx.org/extension/googlecloudtools/datacloud). It brings two significant additions to the workflow:

* **Help for your agent:** MCP tools connect your agent to data services. Skills are Markdown files that give it instructions and best practices for working with your data stack
* **Tools in your IDE:** work with Google’s [Agentic Data Cloud](https://cloud.google.com/data-cloud?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog), from querying databases to deploying an Airflow pipeline, without leaving your editor

### Loading the data

Let’s start with the raw transaction logs in [Google Cloud Storage](https://cloud.google.com/storage?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog). You can ask the agent to create a notebook that loads them into [BigQuery](https://cloud.google.com/bigquery?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog) using [Spark](https://cloud.google.com/products/managed-service-for-apache-spark?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog):

code\_block
:   <ListValue: [StructValue([('code', 'Create a PySpark notebook to ingest JSON transaction logs from gs://financials-clearing-raw/ into the BigQuery table transactions.raw\_transactions.'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f7a09dfad10>)])]>

The agent generates a Jupyter notebook that loads the JSON logs into a BigQuery table named raw\_transactions. You can open the notebook, review the code, and run it using a preconfigured Spark Serverless runtime from the IDE.

![1_spark_runtime](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/1_spark_runtime.gif)

Running a generated PySpark notebook

After the notebook runs, you can open the raw\_transactions table with the Data Agent Kit. The extension allows you to browse the table and inspect its metadata right from the IDE.

![2_raw_table_ide](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_raw_table_ide.max-1000x1000.png)

Inspecting a BigQuery table in the IDE

The records are now in BigQuery, but they aren’t ready for model training yet. First, we’ll handle duplicate and incomplete records, then join the remaining records with info about who sent and received each payment.

### Cleaning it up

Let’s put the cleanup logic into a dbt project so we can run it on each new batch of data. We’ll also test that each transaction appears only once. Prompt the agent:

code\_block
:   <ListValue: [StructValue([('code', 'Create a dbt project in dbt\_project/ for the BigQuery dataset transactions.\r\n\r\nDeduplicate raw\_transactions by transaction\_id in staging. Separate records with null IDs into invalid\_transactions. Join valid records with dim\_payers and dim\_payees to create enriched\_transactions, preserving the is\_fraud label. Add a transaction uniqueness test.'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f7a09dfb390>)])]>

The agent generates a dbt project with SQL models for cleaning and enriching the data. Take a look at the generated code to check how it handles duplicates and joins reference tables. Then run dbt build in the terminal. This builds the staging and enriched tables in BigQuery, along with a separate table for records with missing transaction IDs. dbt also runs the uniqueness test.

![3_dbt_build](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_dbt_build.max-1000x1000.png)

Validating dbt models in the integrated terminal

We also keep the is\_fraud column, which indicates whether a past transaction was fraudulent. We’ll train the model on records with known labels and use it to score new transactions, where we’re unsure yet whether fraud occurred.

### Building the review queue

With the data prepared, let’s ask the agent to create a training notebook using a Random Forest classifier running on Spark Serverless.

code\_block
:   <ListValue: [StructValue([('code', 'Create a PySpark notebook to train a RandomForestClassifier\r\non table transactions.enriched\_transactions.\r\n\r\nPredict is\_fraud, training only on records where the label\r\nis not null. Encode categorical features, scale amounts,\r\nand evaluate the model using ROC AUC. Save the evaluated model to gs://models/fraud\_model.'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f7a09df93d0>)])]>

Review and run the notebook, then check its evaluation output to see how well the model separates fraudulent transactions from legitimate ones. You can also use the Data Agent Kit extension to verify that the trained model artifacts were saved to Google Cloud Storage.

![4_trained_model_gcs](https://storage.googleapis.com/gweb-cloudblog-publish/images/4_trained_model_gcs.max-1000x1000.png)

Verifying the trained model artifacts in Google Cloud Storage

Now we can use the saved model to score transactions that don’t have an is\_fraud value yet:

code\_block
:   <ListValue: [StructValue([('code', 'Create a batch inference notebook that loads the saved model from gs://my\_models/fraud\_model and scores records in transactions.enriched\_transactions where is\_fraud is null.\r\n\r\nWrite transactions with a fraud probability score >= 0.50 to the Spanner table SparkEvalFraudReviewQueue, in the instance cymbal-fraud, database fraud-db.'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f7a09dfbad0>)])]>

In this example, the inference notebook scores the unlabeled transactions in BigQuery and sends those with an estimated fraud probability of 50% or higher to the [Spanner](https://cloud.google.com/spanner?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog) review queue. The flagged records help the team decide where to investigate, but they still need to determine whether fraud occurred.

Look at how the inference notebook filters and writes flagged records, then run it. Once it finishes, query the Spanner table in the IDE to inspect the results.

![5_spanner_results](https://storage.googleapis.com/gweb-cloudblog-publish/images/5_spanner_results.max-1000x1000.png)

Querying flagged transactions in the Spanner table

This table is the list we set out to build. The compliance team can now start reviewing transactions, and we have a workflow that gets records from raw logs into the queue.

So far, we have been kicking off each step ourselves. We can now connect them so the workflow runs automatically each day.

### Running it again tomorrow

Each day we will load the latest logs, apply the dbt transformations, and score unlabeled transactions using the saved model. We’ll use the [Managed Service for Apache Airflow](https://cloud.google.com/products/managed-service-for-apache-airflow?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog) to run these steps in order. Ask the agent:

code\_block
:   <ListValue: [StructValue([('code', 'Create an orchestration pipeline named fraud\_analysis\_pipeline that runs ingestion, the dbt project, and batch inference in that order.\r\n\r\nSchedule it daily at midnight. Use Spark Serverless for the notebooks, including the Spanner connector for inference, and gs://YOUR\_ARTIFACT\_BUCKET for artifact storage.'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f7a09dfb750>)])]>

The agent generates a YAML pipeline definition and deployment configuration. The pipeline definition sets the schedule and dependencies between steps. Meanwhile, the deployment configuration specifies the Airflow environment where it will run.

Data Agent Kit then turns the definition into an Airflow DAG, which you can explore as an interactive graph in the IDE. Open the pipeline under “Orchestration Pipelines” and click a task to inspect it. For notebook tasks, you can follow the link straight back to the code.

![6_pipeline_config](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/6_pipeline_config.gif)

Inspecting a data pipeline

With the Airflow environment configured, click “Run pipeline” in the canvas. Data Agent Kit packages the notebooks and dbt project, deploys the DAG, and triggers a run. Open the pipeline’s execution history to follow its progress. You can also select individual tasks to inspect their status, duration, and logs.

![7_airflow_logs](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/7_airflow_logs.gif)

Kicking off an Airflow DAG and inspecting the logs

Airflow will run the pipeline every day, taking new batches of data from raw logs to the review queue. The compliance team can now focus on flagged transactions, and you’ve automated the work of getting those records to them!

### Try it yourself

If you are ready to try this for yourself, we have [designed a codelab](https://codelabs.developers.google.com/dak-data-science-antigravity-ide?hl=en#0) that walks you through the full setup so you can build and run this workflow. You can also [read our documentation](https://docs.cloud.google.com/data-agent-kit/overview?utm_campaign=CDR_0xaea1deef_default_b563520811&utm_medium=external&utm_source=blog) or check out the skills and tools in the open-source repository on [GitHub](https://github.com/GoogleCloudPlatform/data-agent-kit-plugin).

[Related Article

#### Agentic analytics with the Data Agent Kit

Data Agent Kit is a set of MCP servers and agent skills that helps data developers run data workflows from their IDEs. It’s available bot...

Read Article](https://cloud.google.com/blog/products/data-analytics/agentic-analytics-with-the-data-agent-kit/)
