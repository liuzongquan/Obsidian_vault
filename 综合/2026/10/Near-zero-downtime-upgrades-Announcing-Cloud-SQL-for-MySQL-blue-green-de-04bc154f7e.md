---
title: "Near-zero downtime upgrades: Announcing Cloud SQL for MySQL blue-green deployments"
source: "Google Cloud Blog"
category: "综合"
score: 66
published: "2026-10-29T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/databases/cloud-sql-blue-green-deployments/"
tags: ["Cloud SQL", "蓝绿部署", "MySQL升级"]
---

# Near-zero downtime upgrades: Announcing Cloud SQL for MySQL blue-green deployments

Cloud SQL for MySQL推出托管蓝绿部署预览，实现大版本升级近零停机。

[阅读原文](https://cloud.google.com/blog/products/databases/cloud-sql-blue-green-deployments/)

## 内容

Keeping production databases on supported versions shouldn’t require giving up your weekend. To stay secure, compliant, and with the best performance and newest AI capabilities, organizations need to run on the latest database engine versions. Yet for many teams, major version upgrades mean weeks of cross-team coordination, negotiating narrow maintenance windows, and hours of application downtime. In an era where mission-critical applications and AI agents operate as 24/7 systems of action, even a brief maintenance outage can mean disrupted customer experiences and lost revenue.

To help, we are excited to announce the [**preview of fully managed blue-green deployments in Cloud SQL**](https://docs.cloud.google.com/sql/docs/mysql/about-blue-green-deployments), starting with Cloud SQL for MySQL. You can now execute major version upgrades and configuration updates with minimal downtime via the Google Cloud console or automated CLI scripts. By continuously synchronizing a parallel environment, teams can safely test with production data before a seamless cutover — all while keeping the original database as a reliable safety net after the switchover.

### **Why the upgrade dilemma matters to your business**

Putting off major version upgrades (like moving from MySQL 8.0 to 8.4) exposes you to security vulnerabilities and causes you to miss out on performance improvements and latest AI capabilities. To test changes and avoid in-place upgrade downtime, teams often turn to a blue-green deployment — testing changes on a separate, upgraded staging copy (green) alongside the live database (blue) and switching traffic over once it’s ready. However, manual blue-green setups are incredibly complex to build, synchronize, and safely cut over.

Cloud SQL’s fully managed blue-green deployments can turn your database upgrades from a high-risk weekend project into a predictable, low-downtime operation.

|  |  |
| --- | --- |
| **The traditional upgrade** | **The managed blue-green way** |
| **Late-night maintenance:** Scheduling hours of offline downtime at 2:00 AM on a Saturday. | **Business-hour upgrades:** Staging, sync, and testing happen in the background during normal work hours. |
| **Limited testing options**: Tests are limited to non-production environments, adding operational risks. | **Pre-cutover verification:** Safely testing actual applications against real-time production data copy before any traffic shifts. |
| **High-stress rollbacks:** If an issue is found, rebuilding or restoring from backups takes hours. | **Built-in fallback:** Cancel the upgrade and leave your blue instance as is if issues come up, or keep your “old blue” as a manual fallback after cutover. |

### **The technical differentiators**

With Cloud SQL, managed blue-green deployments automate the entire lifecycle across three stages:

* **Blue environment (production):** Your current primary Cloud SQL instance, which continues serving live application traffic without interruption.
* **Green environment (staging):** A temporary clone of your blue instance that Cloud SQL upgrades to your target database version and keeps in sync via continuous replication.
* **Switchover:** When you're ready to cut over, Cloud SQL briefly sets the blue instance to read-only, finishes the final data synchronization, and promotes the green instance to your new primary database.

![2 - Diagram](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_-_Diagram.max-1000x1000.png)

Three notable capabilities make this release a game-changer for enterprise workloads:

* **Near-zero downtime cutover:** The transition from the old version to the new version is incredibly fast. Organizations using Cloud SQL Enterprise Plus experience **sub-second downtime for maintenance**.
* **No application changes:** When you trigger the switchover, Cloud SQL automatically transfers your existing database IP address, instance name, and backups to the new database. Your developers do not need to rewrite connection strings, modify configuration files, or update client applications.
* **Safe, real-data testing:** You can run real application traffic and queries against the upgraded green environment to verify performance before going live. If you spot an issue, simply delete the deployment before switchover without touching your live database.

### **Simple to orchestrate, built to scale**

Upgrading your database environment can now be initiated in just a few clicks within the console, or via a simple CLI script.

code\_block
:   <ListValue: [StructValue([('code', "# Create the synchronized, upgraded green deployment environment\r\ngcloud sql blue-green-deployments create my-upgrade \\\r\n --source-instance=prod-mysql-db \\\r\n --target-database-version=MYSQL\_8\_4\r\n\r\n# Check the status and get the test endpoint\r\ngcloud sql blue-green-deployments describe my-upgrade \\\r\n--region=us-central1\r\n\r\n# Connect and test the upgraded copy\r\ngcloud sql connect TARGET\_INSTANCE\_NAME --user=admin\r\n\r\n# Switch your live traffic to the upgraded database in seconds\r\ngcloud sql blue-green-deployments switchover my-upgrade\r\n\r\n# Clean up the old database when you're ready\r\ngcloud sql blue-green-deployments delete my-upgrade \\\r\n --region=us-central1 \\\r\n --delete-old-source"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fe1f3d81250>)])]>

With near-zero downtime switchovers, this feature takes the risk out of database upgrades. By shifting maintenance from a weekend chore to a routine daytime task, your team can stay ahead of security lifecycles, unlock the latest AI-ready engine features, and focus on building features that drive business growth, not managing infrastructure risk.

### Try it today

[Near-zero downtime database upgrades](https://docs.cloud.google.com/sql/docs/mysql/about-blue-green-deployments) are available in preview for Cloud SQL for MySQL standalone primary instances, including High Availability configurations, with support for PostgreSQL coming soon.

Get started today by visiting the [Cloud SQL console](https://console.cloud.google.com/sql) or reviewing the [step-by-step documentation](https://cloud.google.com/sql/docs).
