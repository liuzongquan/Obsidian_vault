---
title: "Cross-cloud conversational analytics made simple with open standards"
source: "Google Cloud Blog"
category: "综合"
score: 72
published: "2026-10-14T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/cross-cloud-conversational-analytics-with-borderless-lakehouse/"
tags: ["BigQuery", "Iceberg", "对话式分析"]
---

# Cross-cloud conversational analytics made simple with open standards

Google Cloud 介绍基于 Apache Iceberg REST catalog 的 Borderless Lakehouse，跨云原地查询并用自然语言做对话式分析。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/cross-cloud-conversational-analytics-with-borderless-lakehouse/)

## 内容

The reality for most organizations is that data lives everywhere. As engineering teams expand and adopt specialized platforms for their workloads, enterprise data naturally disperses across multiple clouds and operational systems. When analytical and AI initiatives require context from across the entire organization,these teams traditionally face a difficult trade-off: build complex extraction pipelines to copy data into a central repository or accept fragmented reporting.

Traditional architectures address this fragmentation with scheduled extraction pipelines that copy remote datasets into a central staging warehouse. This approach creates synchronization lag, adds recurring storage costs, and triggers variable network egress fees. When schemas change upstream, pipelines break, and teams spend hours reconciling metrics across out-of-sync dashboards.

BigQuery and Google Cloud’s borderless Lakehouse offer a streamlined way to solve this challenge with a foundation based on the open Apache Iceberg REST catalog specification. Rather than moving data to the compute engine, you can bring Google Cloud compute and generative AI directly to your data, querying it in place across Databricks, Snowflake, and AWS Glue.

In this post, we walk through how to configure Databricks Unity Catalog for federation into BigQuery (AWS Glue and Snowflake set up in appendix),  run a single query joining data across all three external catalogs, and use conversational analytics in BigQuery to explore the consolidated data with natural language.

![1](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_dTgBJRG.max-1000x1000.png)

Figure 1: BigQuery federates metadata across external Apache Iceberg REST catalogs through Lakehouse, enabling in-place conversational analytics without data migration.

### **The borderless lakehouse architecture**

This solution uses [Lakehouse runtime catalog](https://docs.cloud.google.com/lakehouse/docs/about-lakehouse-catalogs) to synchronize metadata from other cloud providers, allowing you to query data with BigQuery or external open source engines through the Apache Iceberg REST catalog endpoint, all without migrating the data. Because Databricks Unity Catalog, Snowflake Horizon Catalog, and AWS Glue Data Catalog support the open Apache Iceberg REST catalog specification, you can apply a consistent connection pattern across all three platforms.

When you run a federated query, Lakehouse runtime catalog separates metadata synchronization from storage access:

* **Metadata synchronization:** Lakehouse runtime catalog  periodically syncs schemas, snapshot pointers, and table definitions from the remote catalog based on a refresh schedule you define.
* **Direct storage access:** During query runtime, a compatible engine reads Parquet data files directly from remote object storage, such as Amazon S3, using temporary credentials issued by the remote platform.

All query processing runs within Google cloud compute such as [BigQuery](https://docs.cloud.google.com/bigquery/docs) or [Managed Service  for Apache Spark](https://docs.cloud.google.com/managed-spark/docs). Remote Databricks clusters, Snowflake virtual warehouses, and AWS compute instances are not invoked during execution.

Authentication follows an explicit three-step deployment pattern: create the federated catalog in Google Cloud, inspect its configuration to retrieve its automatically generated service account, and grant access permissions within the remote platform.

You can use AI to generate sample data. The schema details for tables are provided below. 

### **Configure Databricks Unity Catalog**

We begin in Databricks by preparing the catalog and table. In Unity Catalog, federated access requires that your target schema be associated with an external location registered in Databricks:

code\_block
:   <ListValue: [StructValue([('code', "-- Run inside Databricks SQL workspace\r\nCREATE CATALOG IF NOT EXISTS dbx\_retail\_db;\r\n\r\n-- Declare the managed target location at the schema level\r\nCREATE SCHEMA IF NOT EXISTS dbx\_retail\_db.dbx\_core \r\n MANAGED LOCATION 's3://my-databricks-bucket/retail/data/';\r\n\r\n-- Create the Iceberg dimension table\r\nCREATE TABLE IF NOT EXISTS dbx\_retail\_db.dbx\_core.dim\_products (\r\n product\_key INT,\r\n product\_id STRING,\r\n product\_name STRING,\r\n category STRING,\r\n subcategory STRING,\r\n brand STRING,\r\n price DOUBLE,\r\n cost DOUBLE\r\n)\r\nUSING iceberg;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25ac41b90>)])]>

* You can use AI to generate sample data. The schema details for tables are provided in each section.

Before external engines can read this table, a Databricks metastore administrator must enable **External data access** on the metastore details tab.

Go to Databricks Admin account and under User Management, create a Databricks Service Principal and make a note of its UUID `"6ea7b861-c5a5-xxxx-xxxx-xxxxxxxxxxxx"`

### **Connect Databricks to BigQuery**

Next, create the federated catalog inside Google Cloud using the `gcloud` command-line tool. You will need your Databricks workspace URL and the application ID of your Databricks service principal:

code\_block
:   <ListValue: [StructValue([('code', 'export GCP\_PROJECT\_ID="my-lakehouse-project"\r\nexport GCP\_REGION="us-central1"\r\n\r\ngcloud alpha biglake iceberg catalogs create dbx\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --primary-location="$GCP\_REGION" \\\r\n --catalog-type="federated" \\\r\n --federated-catalog-type="unity" \\\r\n --unity-instance-name="dbc-xxxxxxxx-xxxx.cloud.databricks.com" \\\r\n --unity-catalog-name="dbx\_retail\_db" \\\r\n --unity-service-principal-application-id="6ea7b861-c5a5-xxxx-xxxx-xxxxxxxxxxxx" \\\r\n --refresh-interval="300s"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a7dd490>)])]>

Once created, describe the catalog to view its assigned service account:

code\_block
:   <ListValue: [StructValue([('code', 'gcloud alpha biglake iceberg catalogs describe dbx\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a7dd410>)])]>

Return to Databricks to assign permissions to your service principal:

code\_block
:   <ListValue: [StructValue([('code', '-- Grant catalog traversal permission\r\nGRANT USE CATALOG ON CATALOG dbx\_retail\_db \r\n TO `6ea7b861-c5a5-xxxx-xxxx-xxxxxxxxxxxx`;\r\n\r\n-- Grant schema and read permissions\r\nGRANT USE SCHEMA,EXTERNAL USE SCHEMA, SELECT ON SCHEMA dbx\_retail\_db.dbx\_core \r\n TO `6ea7b861-c5a5-xxxx-xxxx-xxxxxxxxxxxx`;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd5590>)])]>

You must grant the `EXTERNAL USE SCHEMA` privilege to the Databricks Service Principal on the target schemas or catalog to enable credential vending for external data access.

Finally, to complete the connection, configure the federation policy on the Databricks service principal with the following details - 

1. Issuer URL\* -  <https://accounts.google.com>
2. Subject\* -  numeric subject ID returned by the catalog describe command eg 1124251400450xxxxxxxx
3. Audiences - https://accounts.cloud.databricks.com

### **Run one query across three clouds**

Federated Iceberg tables are addressed in BigQuery using four-part paths: `project.catalog.namespace.table`.

In our environment, sales transactions reside natively in BigQuery:

code\_block
:   <ListValue: [StructValue([('code', 'CREATE SCHEMA IF NOT EXISTS local\_retail\_dataset\r\nOPTIONS(location="us-central1");\r\n\r\nCREATE OR REPLACE TABLE `my-lakehouse-project.local\_retail\_dataset.fact\_sales` (\r\n sale\_id STRING,\r\n sale\_date DATE,\r\n customer\_key INT64,\r\n product\_key INT64,\r\n store\_key INT64,\r\n quantity INT64,\r\n unit\_price NUMERIC,\r\n discount NUMERIC,\r\n total\_revenue NUMERIC,\r\n total\_cost NUMERIC,\r\n margin NUMERIC\r\n)\r\nPARTITION BY sale\_date\r\nCLUSTER BY store\_key, product\_key;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd7110>)])]>

We can now run a single SQL query joining our native sales transactions with customer records in Snowflake, product lines in Databricks, and store locations in AWS Glue:

code\_block
:   <ListValue: [StructValue([('code', "SELECT \r\n c.first\_name || ' ' || c.last\_name AS customer\_name, -- From Snowflake Iceberg\r\n p.product\_name, -- From Databricks Iceberg\r\n s.store\_name, -- From AWS S3 Iceberg\r\n SUM(f.quantity) AS total\_units\_sold, -- From BigQuery native fact\r\n SUM(f.total\_revenue) AS total\_sales\_revenue -- From BigQuery native fact\r\nFROM `my-lakehouse-project.local\_retail\_dataset.fact\_sales` f\r\nINNER JOIN `my-lakehouse-project.sf\_retail\_db.CORE.DIM\_CUSTOMERS` c \r\n ON f.customer\_key = c.customer\_key\r\nINNER JOIN `my-lakehouse-project.dbx\_retail\_db.dbx\_core.dim\_products` p \r\n ON f.product\_key = p.product\_key\r\nINNER JOIN `my-lakehouse-project.glue\_retail\_db.glue\_retail\_db.dim\_stores` s \r\n ON f.store\_key = s.store\_key\r\nGROUP BY 1, 2, 3\r\nORDER BY total\_sales\_revenue DESC\r\nLIMIT 10;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd46d0>)])]>

BigQuery processes the joins in place. Notice that Snowflake identifiers appear in uppercase (`CORE.DIM_CUSTOMERS`), while Databricks and AWS Glue maintain lowercase table paths.

![2](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_rJTiq5W.max-1000x1000.png)

Figure 2 - Query results combining data across Snowflake, Databricks, and AWS Glue.

### **Explore cross-cloud data with natural language**

Because federated Iceberg tables behave like native tables within BigQuery, downstream analytical features inherit access directly. You can point conversational analytics in BigQuery at these federated schemas to let team members explore cross-cloud data using natural language prompts.

To give conversational analytics full operational context, we save our federated join as a logical view:

code\_block
:   <ListValue: [StructValue([('code', "CREATE OR REPLACE VIEW `my-lakehouse-project.local\_retail\_dataset.v\_omnichannel\_sales\_pulse` AS\r\nSELECT \r\n f.sale\_id,\r\n f.sale\_date,\r\n c.first\_name || ' ' || c.last\_name AS customer\_name,\r\n c.country AS customer\_country,\r\n p.product\_name,\r\n p.category AS product\_category,\r\n p.brand AS product\_brand,\r\n s.store\_name,\r\n s.city AS store\_city,\r\n s.region AS store\_region,\r\n f.quantity,\r\n f.total\_revenue,\r\n f.margin\r\nFROM `my-lakehouse-project.local\_retail\_dataset.fact\_sales` f\r\nINNER JOIN `my-lakehouse-project.sf\_retail\_db.CORE.DIM\_CUSTOMERS` c \r\n ON f.customer\_key = c.customer\_key\r\nINNER JOIN `my-lakehouse-project.dbx\_retail\_db.dbx\_core.dim\_products` p \r\n ON f.product\_key = p.product\_key\r\nINNER JOIN `my-lakehouse-project.glue\_retail\_db.glue\_retail\_db.dim\_stores` s \r\n ON f.store\_key = s.store\_key;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd7cd0>)])]>

#### Analyze sales performance in natural language

When you ask conversational analytics in BigQuery:

"Who are our top customers by total sales revenue, what products did they buy, and which stores did they shop at?"

Conversational analytics evaluates the schema across all three remote catalogs, generates the SQL statement, executes the query, and presents the response.

![3](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_7V8coFu.max-1000x1000.png)

Figure 3: Conversational analytics in BigQuery translates plain-language prompts into federated queries across Snowflake, Databricks, and AWS Glue.

### **Plan for caching and data residency**

Before deploying federated catalogs in production, consider these operational behaviors:

* **Background refresh timing:** The `--refresh-interval` flag controls metadata synchronization. The minimum interval is 300 seconds. For larger catalogs containing hundreds of tables, metadata retrieval can take longer. If a sync cycle overruns, BigQuery skips the next scheduled run to avoid task queuing.
* **Automatic query caching:** BigQuery caches retrieved cross-cloud data blocks in the region where your federated catalog resides (e.g. `us-central1`). This helps reduce network transfer on repeated queries. Because cached blocks reside within Google Cloud storage in that region, confirm that this aligns with your organization's data residency policies.
* **Encryption controls:** Cross-cloud cache blocks use Google-managed encryption keys. If your organization enforces the `constraints/gcp.restrictNonCmekServices` policy constraint, BigQuery bypasses the cache and reads directly from remote storage for every query.
* **Monitoring access metrics:** You can evaluate cache utilization in your query execution plans. Check the `objectStorageStats` section in BigQuery job statistics to compare `cacheBytesRead` against `objectStorageBytesRead`.

### Next steps

In summary, Google Cloud’s borderless Lakehouse helps you activate your data regardless of where it lives without costly migrations or building additional data pipelines.   Get started today by reviewing the [borderless Lakehouse architecture documentation](https://docs.cloud.google.com/lakehouse/docs/about-cross-cloud-data-access) to learn more about supported regions and credential configurations. You can work through the [borderless Lakehouse codelab](https://docs.cloud.google.com/lakehouse/docs/cross-cloud-data-access-codelab) to practice federating external catalogs step-by-step. Finally, connect with your Google Cloud account team or customer engineer to evaluate borderless lakehouse patterns for your specific data platforms or industries.

---

### Appendix

**Setting up Snowflake and AWS Glue cross cloud data access**

### Connect Snowflake and Big Query

#### Configure Snowflake Horizon Catalog

We begin in Snowflake by creating the database, schema, and Iceberg table. In Snowflake Horizon, managed Iceberg tables expose an open Apache Iceberg REST catalog interface automatically:

code\_block
:   <ListValue: [StructValue([('code', "-- Run inside Snowflake SQL worksheet\r\nCREATE DATABASE IF NOT EXISTS sf\_retail\_db;\r\nCREATE SCHEMA IF NOT EXISTS sf\_retail\_db.core;\r\n\r\n-- Create the Iceberg dimension table\r\nCREATE OR REPLACE ICEBERG TABLE sf\_retail\_db.core.dim\_customers (\r\n customer\_key INTEGER,\r\n customer\_id VARCHAR,\r\n first\_name VARCHAR,\r\n last\_name VARCHAR,\r\n email VARCHAR,\r\n gender VARCHAR,\r\n country VARCHAR,\r\n signup\_date DATE\r\n\r\n)\r\nCATALOG = 'SNOWFLAKE'\r\nEXTERNAL\_VOLUME = 'SNOWFLAKE\_MANAGED';"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd56d0>)])]>

Before external engines can read this catalog, configure a dedicated reader role and grant traversal permissions across the database, schema, and table. 

SQL

code\_block
:   <ListValue: [StructValue([('code', '-- Create a dedicated reader role\r\nCREATE ROLE IF NOT EXISTS gcp\_lakehouse\_reader\_role;\r\n\r\n-- Grant database and schema traversal permissions\r\nGRANT USAGE ON DATABASE sf\_retail\_db TO ROLE gcp\_lakehouse\_reader\_role;\r\nGRANT USAGE ON SCHEMA sf\_retail\_db.core TO ROLE gcp\_lakehouse\_reader\_role;\r\n\r\n-- Grant read access on the target table\r\nGRANT SELECT ON TABLE sf\_retail\_db.core.dim\_customers TO ROLE gcp\_lakehouse\_reader\_role;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd4b50>)])]>

Next, create the federated catalog inside Google Cloud using the `gcloud` command-line tool. You will need your Snowflake account identifier, the reader role, and the root Iceberg database name:

bash

code\_block
:   <ListValue: [StructValue([('code', 'export GCP\_PROJECT\_ID="my-lakehouse-project"\r\nexport GCP\_REGION="us-central1"\r\n\r\ngcloud alpha biglake iceberg catalogs create sf\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --primary-location="$GCP\_REGION" \\\r\n --catalog-type="federated" \\\r\n --federated-catalog-type="snowflake" \\\r\n --snowflake-account-identifier="xy12345-ab67890" \\\r\n --snowflake-warehouse="SF\_RETAIL\_DB" \\\r\n --snowflake-role="gcp\_lakehouse\_reader\_role" \\\r\n --refresh-interval="300s"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd6b10>)])]>

In the Apache Iceberg REST specification, `--snowflake-warehouse` references the catalog root database name (`SF_RETAIL_DB`), not a virtual compute warehouse.

Once created, describe the catalog to view its assigned numeric service account ID:

bash

code\_block
:   <ListValue: [StructValue([('code', 'gcloud alpha biglake iceberg catalogs describe sf\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --format=\'value(biglake-service-account-id)\''), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd76d0>)])]>

Return to Snowflake to bind Google Cloud's numeric identity to a passwordless service user via Workload Identity Federation (WIF):

SQL

code\_block
:   <ListValue: [StructValue([('code', "-- Run inside Snowflake SQL worksheet\r\nUSE ROLE ACCOUNTADMIN;\r\n\r\n-- Bind Google Cloud's numeric identity to a passwordless service user\r\nCREATE OR REPLACE USER snowflake\_service\_user\r\n TYPE = SERVICE\r\n WORKLOAD\_IDENTITY = (\r\n TYPE = GCP\r\n SUBJECT = '102669xxxxxxxxxxxxxxxxx' -- Numeric subject ID returned by gcloud describe\r\n )\r\n DEFAULT\_ROLE = gcp\_lakehouse\_reader\_role\r\n COMMENT = 'Service user for Lakehouse catalog federation over WIF';\r\n\r\n-- Grant the reader role to this service user\r\nGRANT ROLE gcp\_lakehouse\_reader\_role TO USER snowflake\_service\_user;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd4a10>)])]>

This establishes passwordless authentication over OpenID Connect, allowing BigQuery to discover table metadata and vend temporary query-time credentials directly from Snowflake Horizon.

### Configure AWS Glue Data Catalog

We begin in AWS by preparing the IAM identity, establishing access permissions across AWS Glue and Amazon S3, and registering the Iceberg table.

First, create a placeholder trust policy named `trust_policy.json`. This allows you to provision the AWS IAM role before Google Cloud assigns the unique catalog service agent:

code\_block
:   <ListValue: [StructValue([('code', '{\r\n "Version": "2012-10-17",\r\n "Statement": [\r\n {\r\n "Effect": "Allow",\r\n "Principal": {\r\n "Federated": "accounts.google.com"\r\n },\r\n "Action": "sts:AssumeRoleWithWebIdentity",\r\n "Condition": {\r\n "StringEquals": {\r\n "accounts.google.com:aud": ["PLACEHOLDER\_VALUE"],\r\n "accounts.google.com:sub": ["PLACEHOLDER\_VALUE"]\r\n }\r\n }\r\n }\r\n ]\r\n}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dd7d90>)])]>

Create the IAM role using the AWS CLI. Setting a 12-hour session duration (`43200` seconds) prevents credential expiration during long-running analytical queries:

code\_block
:   <ListValue: [StructValue([('code', 'export AWS\_ROLE\_NAME="lakehouse\_glue\_federation\_role"\r\n\r\naws iam create-role \\\r\n --role-name "$AWS\_ROLE\_NAME" \\\r\n --assume-role-policy-document file://trust\_policy.json \\\r\n --max-session-duration 43200'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259630ed0>)])]>

Next, define the permissions policy in a file named `permissions_policy.json`. This policy grants BigQuery permission to read the AWS Glue catalog metadata and access the underlying Parquet data files in Amazon S3:

code\_block
:   <ListValue: [StructValue([('code', '{\r\n "Version": "2012-10-17",\r\n "Statement": [\r\n {\r\n "Sid": "GlueCatalogRead",\r\n "Effect": "Allow",\r\n "Action": [\r\n "glue:GetCatalog",\r\n "glue:GetDatabase",\r\n "glue:GetDatabases",\r\n "glue:GetTable",\r\n "glue:GetTables"\r\n ],\r\n "Resource": "arn:aws:glue:us-east-2:123456789012:\*"\r\n },\r\n {\r\n "Sid": "S3BucketAndObjectRead",\r\n "Effect": "Allow",\r\n "Action": [\r\n "s3:ListBucket",\r\n "s3:GetObject"\r\n ],\r\n "Resource": [\r\n "arn:aws:s3:::my-glue-iceberg-bucket",\r\n "arn:aws:s3:::my-glue-iceberg-bucket/\*"\r\n ]\r\n }\r\n ]\r\n}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a11cbd0>)])]>

Attach this permissions policy to your newly created role:

code\_block
:   <ListValue: [StructValue([('code', 'aws iam put-role-policy \\\r\n --role-name "$AWS\_ROLE\_NAME" \\\r\n --policy-name "lakehouse\_glue\_federation\_policy" \\\r\n --policy-document file://permissions\_policy.json'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a11e210>)])]>

**Important (AWS Lake Formation):** If your AWS environment uses AWS Lake Formation, verify that the `IAMAllowedPrincipals` group has access to the target database and table (or grant explicit Lake Formation permissions to `lakehouse_glue_federation_role if the bucket is registered with AWS Lake Formation`). Without this, Lake Formation security settings will block the IAM role from accessing catalog metadata.

With permissions in place, create the database and Iceberg table in AWS Glue using Amazon Athena:

code\_block
:   <ListValue: [StructValue([('code', "-- Run inside Amazon Athena\r\nCREATE DATABASE IF NOT EXISTS glue\_retail\_db;\r\n\r\nCREATE TABLE IF NOT EXISTS glue\_retail\_db.dim\_stores (\r\n store\_key INT,\r\n store\_id STRING,\r\n store\_name STRING,\r\n city STRING,\r\n state STRING,\r\n region STRING,\r\n manager STRING,\r\n opened\_date DATE\r\n\r\n)\r\nLOCATION 's3://my-glue-iceberg-bucket/retail/dim\_stores/'\r\nTBLPROPERTIES (\r\n 'table\_type'='ICEBERG', \r\n 'format'='parquet', \r\n 'write\_compression'='zstd' \r\n\r\n);"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a11f110>)])]>

### Connect AWS Glue to BigQuery

Next, register the federated catalog inside Google Cloud using the `gcloud` command-line tool. You will need your 12-digit AWS Account ID, AWS Region, and the role ARN created above:

code\_block
:   <ListValue: [StructValue([('code', 'export GCP\_PROJECT\_ID="my-lakehouse-project"\r\nexport GCP\_REGION="us-central1"\r\nexport AWS\_REGION="us-east-2"\r\nexport AWS\_ACCOUNT\_ID="123456789012"\r\n\r\ngcloud alpha biglake iceberg catalogs create glue\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --primary-location="$GCP\_REGION" \\\r\n --catalog-type="federated" \\\r\n --federated-catalog-type="glue" \\\r\n --glue-warehouse="$AWS\_ACCOUNT\_ID" \\\r\n --glue-aws-region="$AWS\_REGION" \\\r\n --glue-aws-role-arn="arn:aws:iam::${AWS\_ACCOUNT\_ID}:role/lakehouse\_glue\_federation\_role"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a11e850>)])]>

To prevent premature background refresh failures while the AWS trust policy propagates, initialize the catalog without setting a refresh schedule.

Next, extract the unique numeric subject ID assigned to the catalog by Google Cloud:

code\_block
:   <ListValue: [StructValue([('code', 'export LAKEHOUSE\_SA\_ID=$(gcloud alpha biglake iceberg catalogs describe glue\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --format="value(biglake-service-account-id)")\r\n\r\necho "Assigned Lakehouse Service Account ID: $LAKEHOUSE\_SA\_ID"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc259dc6b90>)])]>

Return to the AWS CLI and update your IAM role's trust policy, replacing the placeholder with the verified Google Cloud identity:

code\_block
:   <ListValue: [StructValue([('code', 'cat > trust\_policy\_final.json << EOF\r\n{\r\n "Version": "2012-10-17",\r\n "Statement": [\r\n {\r\n "Effect": "Allow",\r\n "Principal": {\r\n "Federated": "accounts.google.com"\r\n },\r\n "Action": "sts:AssumeRoleWithWebIdentity",\r\n "Condition": {\r\n "StringEquals": {\r\n "accounts.google.com:aud": [\r\n "$LAKEHOUSE\_SA\_ID"\r\n ],\r\n "accounts.google.com:sub": [\r\n "$LAKEHOUSE\_SA\_ID"\r\n ]\r\n }\r\n }\r\n }\r\n ]\r\n}\r\nEOF\r\n\r\naws iam update-assume-role-policy \\\r\n --role-name "$AWS\_ROLE\_NAME" \\\r\n --policy-document file://trust\_policy\_final.json'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a516b50>)])]>

### 5. Enable metadata synchronization and verify

bash

code\_block
:   <ListValue: [StructValue([('code', 'gcloud alpha biglake iceberg catalogs update glue\_retail\_db \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --refresh-interval="300s"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a515f50>)])]>

Verify that the namespaces are discovered and synchronized:

bash

code\_block
:   <ListValue: [StructValue([('code', '# Verify namespaces synchronized from AWS Glue\r\ngcloud alpha biglake iceberg namespaces list \\\r\n --project="$GCP\_PROJECT\_ID" \\\r\n --catalog="glue\_retail\_db"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc25a515210>)])]>
