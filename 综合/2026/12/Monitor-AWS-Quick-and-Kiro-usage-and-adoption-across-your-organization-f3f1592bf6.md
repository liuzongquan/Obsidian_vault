---
title: "Monitor AWS Quick and Kiro usage and adoption across your organization"
source: "AWS Machine Learning Blog"
category: "综合"
score: 70
published: "2026-12-04T23:47:36+08:00"
link: "https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/"
tags: ["AWS Quick", "Kiro", "用量监控"]
---

# Monitor AWS Quick and Kiro usage and adoption across your organization

AWS发布开源脚本，将Quick与Kiro的聊天、agent小时等用量日志写入S3并生成数据集与仪表盘。

[阅读原文](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/)

## 内容

When leadership asks who uses [AWS Quick](https://aws.amazon.com/quick/) and [Kiro](https://kiro.dev/), how much, and where agent hours go, you need answers that trace back to records. Administrators also ask for agent hours by team, which supports internal cost allocation by team, and for usage by surface, such as desktop and web.

Quick provides usage datasets that hold those records in your account. A guided, [open source setup script](https://github.com/aws-samples/sample-amazon-quick-suite-knowledge-hub/tree/dbcf6a2eaa4bea70f497aaf721a125b0a0c2f3ab/infrastructure/quick-usage-analytics) delivers four kinds of usage logs to an [Amazon Simple Storage Service (Amazon S3)](https://aws.amazon.com/s3/) bucket that you own. The logs cover chat activity, agent hours, feedback, and index usage. The script then creates Quick datasets and an optional starter dashboard on them. You can ask the datasets questions in plain language, explore them on the dashboard, and join them with Kiro usage reports and organizational data.

In this post, we show how to set up the usage datasets and ask questions about them. We also cover who can read them, how to extend them with Kiro and organizational data using two additional scripts, and what they can’t answer.

## Solution overview

AWS Quick publishes usage events as vended logs. The setup script creates [Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) deliveries that write those events to an S3 bucket that you own. It then creates [AWS Glue](https://aws.amazon.com/glue/) tables, an [Amazon Athena](https://aws.amazon.com/athena/) workgroup, and four [SPICE](https://docs.aws.amazon.com/quick/latest/userguide/spice.html) datasets: chat activity, agent hours, feedback, and index usage.

Figure 1 shows the flow. The data supports usage reporting and internal cost allocation.

[![Flow of AWS Quick usage events through CloudWatch Logs delivery to an S3 bucket, then AWS Glue tables, an Athena workgroup, and four SPICE datasets](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-1.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-1.png)

Figure 1: AWS Quick usage data flow from vended logs to Quick datasets

In Figure 1, Kiro reports in S3 and AWS IAM Identity Center users become datasets that join the base datasets and feed additional dashboards.

Run the script in each Region that you report on. Logging starts when setup finishes ([Monitoring AWS Quick using CloudWatch Logs](https://docs.aws.amazon.com/quick/latest/userguide/monitoring-cloudwatch-logs.html)). When enabled, the daily schedule refreshes each dataset in full at 02:00 UTC, and you can choose **Refresh now** for sooner results.

## Prerequisites and access

You need the following:

* An AWS account with AWS Quick in the Region that you want to report on, such as us-east-1.
* A Quick user with the Admin or Admin Pro role, who becomes the dataset owner.
* A role in the same account with the right permissions to run the script. The script creates S3 buckets, CloudWatch Logs deliveries, Athena and AWS Glue resources, IAM policies, and Quick resources.
* The setup script from the [GitHub repository](https://github.com/aws-samples/sample-amazon-quick-suite-knowledge-hub/tree/dbcf6a2eaa4bea70f497aaf721a125b0a0c2f3ab/infrastructure/quick-usage-analytics).

The logs identify people, because each `user_arn` includes the Quick username, often an email address. IAM access and Quick sharing are separate. Anyone with IAM access to the bucket can read the records. In Quick, only the dataset owner can use the datasets and dashboard until you share them, and every viewer then sees individual activity.

Setting the default access policy to Deny is optional and applies to the whole Quick account. Users and groups without an IAM policy assignment lose access to the S3, Athena, [Amazon Redshift](https://aws.amazon.com/redshift/), and [Amazon Relational Database Service (Amazon RDS)](https://aws.amazon.com/rds/) data they use today, administrators included. You can switch back to Allow at any time.

## Set up, verify, and ask a question

In [AWS CloudShell](https://aws.amazon.com/cloudshell/) in the same Region, choose **Actions**, then **Upload file**, and upload `quick_usage_datasets_setup.py`. Preview, then run:

```
python3 quick_usage_datasets_setup.py --dry-run
python3 quick_usage_datasets_setup.py --region us-east-1
```

Confirm your account ID, then enter the phrase that each step shows, such as `CREATE BUCKET`. The retention prompt sets how many days logs stay in a new bucket, 365 by default. `--bucket` reuses a bucket that you own, and the script adds files only under `quick-usage-analytics/`. For default access, enter `DENY DEFAULT ACCESS` or `SKIP AND ACCEPT EXPOSURE`.

To verify the setup, check the following:

1. Delivery: Run `aws s3 ls s3://<BUCKET_NAME>/quick-usage-analytics/ --recursive` and look for `.log.gz` files under each dataset prefix.
2. Ingestion: After 10 to 15 minutes, choose **Refresh now** on each `quick-usage-*` dataset and confirm that it loads rows.
3. Viewer access: Open the dashboard as an intended viewer, and confirm that someone you didn’t share it with can’t.

Now ask a question with a defined metric and period. In Quick chat, ask: “How many chat messages did distinct users send in the reporting period?” A message is one chat record, and users are distinct `user_arn` values. To reconcile the answer, count the same records in Athena for the same dates as the dashboard filters:

```
SELECT count(*) AS messages, count(DISTINCT user_arn) AS users
FROM quick_usage_chat
WHERE from_unixtime(CAST(event_timestamp AS bigint) / 1000) >= TIMESTAMP '<START_DATE> 00:00:00'
AND from_unixtime(CAST(event_timestamp AS bigint) / 1000) < TIMESTAMP '<DAY_AFTER_END_DATE> 00:00:00';
```

In the example, Athena returned 970 messages from 8 users, matching the Messages and Active users tiles in Figure 2. The figures use one reporting period and the Month time scale, so each tile covers the whole period.

[![Quick dashboard chat adoption and performance sheet with Messages and Active users tiles](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-2.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-2.png)

Figure 2: Chat adoption and performance sheet

For feedback, the Not Useful share is Not Useful ratings divided by all ratings in the period. In the example, Figure 3 shows 227 ratings, and 23.3% (53) were Not Useful. Athena returned the same counts.

[![Quick feedback sheet showing 227 ratings with 23.3 percent marked Not Useful](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-3.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-3.png)

Figure 3: Feedback sheet

Figure 4 shows agent hours by service.

[![Quick dashboard sheet showing agent hours by service](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-4.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-4.png)

Figure 4: Agent hours sheet

## Add Kiro usage

After the base setup, an additional script adds Kiro usage. You need a Kiro profile in the same account, Kiro administrator permissions, and CloudShell in that profile’s Region.

```
python3 kiro_usage_datasets_setup.py
```

The script creates the `kiro-usage-*` datasets and the **AWS Quick and Kiro usage** dashboard. Kiro reports one row for each user, day, and client, so count distinct users, not rows, for monthly reporting.

The `kiro-usage-quick_kiro_by_user` dataset holds one row for each user and day, joined on `user_id`. Identities from a different identity store appear as two rows, and records with an empty `user_id` can’t match. In the example, `kiro-usage-user_report` loaded the same 399 rows as the files (Figure 5).

[![Kiro usage user report dataset showing 399 rows loaded in AWS Quick](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-5.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-5.png)

Figure 5: Kiro usage user report dataset

## Add organizational context

A second script adds organizational context. Quick must authenticate through AWS IAM Identity Center, and your users need their organizational fields filled in.

```
python3 quick_usage_org.py
```

The script creates `quick-org-identity-center-users`, a `quick-usage-<dataset>-with-org` copy of each usage dataset, and the **AWS Quick usage by organization** dashboard. Only the `-with-org` datasets receive the `org_` attributes, such as cost center and department. They refresh with the usage data, but the attributes change only when you rerun `quick_usage_org.py`. The user dataset is personal data.

Figure 6 shows the organization dashboard, which adds division, department, and cost center filters to each sheet.

[![AWS Quick usage by organization dashboard with division, department, and cost center filters](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-6.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-6.png)

Figure 6: AWS Quick usage by organization dashboard

## Costs and cleanup

Costs come from Athena scans for each refresh, SPICE capacity, S3 storage, and CloudWatch Logs delivery ([Quick](https://aws.amazon.com/quick/pricing/), [Athena](https://aws.amazon.com/athena/pricing/), [S3](https://aws.amazon.com/s3/pricing/), and [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) pricing). In one example week, the logs were about 89 KB, the datasets used about 0.3 MB of SPICE capacity, and a daily refresh scanned about 77 KB in Athena.

To clean up, run `--destroy` on the Kiro and organization scripts first, because they read the base datasets. Then run this command:

```
python3 quick_usage_datasets_setup.py --destroy
```

Each removal asks for its own phrase. It deletes the starter analysis and dashboard, including your customizations. It deletes the log files under `quick-usage-analytics/`, keeps a bucket that you brought, and leaves the delivery statement in the bucket policy. Deleted usage logs can’t be recovered.

## Conclusion

We showed how to set up the AWS Quick usage datasets and ask questions about them in natural language. We also covered the starter dashboard, who can read the data, and where the data stops. For more information about index storage, see [Monitor index storage usage](https://docs.aws.amazon.com/quick/latest/userguide/index-usage-monitoring.html). To start, use the [GitHub repository](https://github.com/aws-samples/sample-amazon-quick-suite-knowledge-hub/tree/dbcf6a2eaa4bea70f497aaf721a125b0a0c2f3ab/infrastructure/quick-usage-analytics) and its README. To run your own pipeline, see [Build an enterprise observability solution for AWS Quick](https://aws.amazon.com/blogs/machine-learning/build-an-enterprise-observability-solution-for-amazon-quick/).

---

## About the authors

![Mohit Banka](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-7.jpg)

### Mohit Banka

Mohit is a Senior Product Manager – Technical External Services at AWS, where he works on analytics and governance for AWS Quick. His work gives enterprise administrators clear visibility into how AI agents and analytics are used across their organizations, through admin observability, operational insights, and agent usage analytics. He also provides enterprise customers the controls they need to adopt AI agents at scale, from access permissions and guardrails to model management, data loss prevention, and usage limits. Mohit has been at Amazon since 2019.

![Vineet Kachhawaha](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-8.jpg)

### Vineet Kachhawaha

Vineet is a Sr. Worldwide Agentic AI Solution Architect at AWS, focused on AWS Quick. He works closely with enterprise customers and partners to design, deploy, and scale agentic AI-driven solutions. Vineet also co-led the AWS for Legal Tech initiative, helping legal and compliance organizations harness AI/ML to drive business value. He loves building and tinkering with agentic AI solutions and considers himself a lifelong learner. Vineet regularly speaks at AWS events and industry conferences, sharing his expertise on generative AI and agentic architectures.

![Eyal Shalev](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-9.jpg)

### Eyal Shalev

Eyal is a software developer on AWS Quick. He is passionate about expanding the frontier of GenAI products for the benefit of AWS customers. Previously worked to deliver autonomous shopping in “Just Walk Out” stores. Eyal is always excited to empower customers with the latest cutting edge tech.

![Ram Khoury](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-10.jpg)

### Ram Khoury

Ram is a Software Development Engineer at AWS, building for AWS Quick. Since joining Amazon in 2025, he has delivered features across several parts of Quick, and he now continues that work on analytics and observability. He enjoys working on innovative projects that bridge the gap between *cutting-edge AI* and what customers really need.

![Tohar Gilbar](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/11/25/ML-22467-11.jpg)

### Tohar Gilbar

Tohar is a Software Development Engineer on AWS Quick. He has worked on the product since its early proof-of-concept versions and now focuses on giving administrators visibility into how it’s used. Outside of work, he’s a proud dad and enjoys a quick game of chess whenever he can.
