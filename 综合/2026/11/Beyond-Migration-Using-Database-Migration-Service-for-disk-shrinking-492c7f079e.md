---
title: "Beyond Migration: Using Database Migration Service for disk shrinking"
source: "Google Cloud Blog"
category: "综合"
score: 62
published: "2026-11-03T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/databases/use-dms-to-shrink-cloud-sql-for-sql-server-disk/"
tags: ["Database Migration Service", "Cloud SQL", "磁盘收缩"]
---

# Beyond Migration: Using Database Migration Service for disk shrinking

Google Cloud 介绍用数据库迁移服务 DMS 对 Cloud SQL for SQL Server 做低停机磁盘收缩。

[阅读原文](https://cloud.google.com/blog/products/databases/use-dms-to-shrink-cloud-sql-for-sql-server-disk/)

## 内容

When database engineers hear “database migration", they typically think of a one-time onboarding pathway—moving databases from on-premises environments to the cloud, or between different cloud providers.

However, Google Cloud's [Database Migration Service](https://cloud.google.com/database-migration) (DMS) supports [Cloud SQL for SQL Server as a source](https://medium.com/google-cloud/optimize-cloud-sql-for-sql-server-with-database-migration-service-f2a399ea6e07). This opens up powerful, non-traditional operational patterns for SQL Server customers within Google Cloud. Because DMS enables continuous, low-downtime database replication between Cloud SQL instances—whether in the same project, across different projects, or across regions—it can serve as an everyday utility for day-two operations like storage management.

In this post, we explore a compelling operational use case for DMS with Cloud SQL for SQL Server: executing disk shrinks with minimal application downtime.

### **Why should I shrink my disk?**

In many production environments, database storage only moves in one direction: up. Features like Cloud SQL [automatic storage increase](https://docs.cloud.google.com/sql/docs/sqlserver/instance-settings#automatic-storage-increase-2ndgen) are essential for preventing out-of-space outages during unexpected traffic spikes, large batch imports, index maintenance, or temporary staging loads. Similarly, over the lifecycle of an application, you might archive historical records, purge obsolete data, or drop unused indexes.

When data is deleted, SQL Server marks the freed space inside your data files (.mdf, .ndf) as reusable for future writes; similarly, log truncation frees up space within transaction log files (.ldf). However, the database files themselves continue to hold their peak used space unless AUTO\_SHRINK is configured — a setting that is generally not recommended in production due to severe index fragmentation and performance overhead.

With a manual shrink operation on the database files using [DBCC SHRINKFILE](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-shrinkfile-transact-sql?view=sql-server-ver17), you can release that unused space from SQL Server files back to the underlying disk. Even after shrinking the database files, though, the Cloud SQL persistent disk remains at its peak allocated capacity. If you do not expect your database to grow back into that allocated disk space anytime soon, you should consider shrinking the disk itself to reduce ongoing storage costs — especially in scenarios such as:

**After major data archiving or purging:** You have permanently moved historical data to cold storage or BigQuery and your active dataset is now a fraction of its peak size.

**Recovering from one-time storage spikes:** A runaway transaction, large data migration, or temporary staging load triggered storage auto-increase, leaving you paying for terabytes of provisioned disk capacity you no longer need.

**Post-refactoring or schema optimization:** You have split tables out of a monolithic database into separate services, dropped large unused indexes, or applied data compression.

The query below allows you to inspect both the allocated capacity and available free space for each database file fo a database:

code\_block
:   <ListValue: [StructValue([('code', "SELECT \r\n DB\_NAME() AS [DatabaseName],\r\n name AS [LogicalName],\r\n type\_desc AS [FileType],\r\n -- Allocated size on disk (converted from 8KB pages to MB)\r\n CAST(size / 128.0 AS DECIMAL(18, 2)) AS [AllocatedSize\_MB], \r\n -- Actually used space inside the file\r\n CAST(FILEPROPERTY(name, 'SpaceUsed') / 128.0 AS DECIMAL(18, 2)) AS [UsedSpace\_MB], \r\n -- Free space left in the allocated file\r\n CAST((size - FILEPROPERTY(name, 'SpaceUsed')) / 128.0 AS DECIMAL(18, 2)) AS [FreeSpace\_MB], \r\n -- Percentage of allocated space that is used\r\n CAST((FILEPROPERTY(name, 'SpaceUsed') \* 100.0) / size AS DECIMAL(18, 2)) AS [SpaceUsed\_Percent]\r\nFROM sys.database\_files;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f85d7c3cf10>)])]>

You can monitor the following key Cloud SQL metrics in Cloud Monitoring to identify whether your provisioned disk quota significantly exceeds actual disk usage, indicating an opportunity for disk shrinking:

* `database/disk/bytes_used`: Tracks the actual amount of disk space currently consumed by your database files and logs.
* `database/disk/quota`: Represents the total provisioned disk capacity allocated to your instance.

Cloud SQL provides a built-in [storage shrink feature](https://docs.cloud.google.com/sql/docs/sqlserver/about-storage-shrink) to reclaim this unallocated disk space, which works well when your workload can tolerate a planned maintenance window. However, native disk shrinking requires instance downtime proportional to the total allocated disk size — which can mean hours of offline maintenance for multi-terabyte drives.

If your production SLAs cannot accommodate extended downtime, Database Migration Service (DMS) offers a minimal-downtime alternative. By continuously replicating your databases to a newly provisioned Cloud SQL instance with a smaller, right-sized disk, you can reclaim unused storage while your application stays online — requiring only a brief cutover window. To understand why this approach keeps your cutover window so short, let's first look at how DMS replicates data between Cloud SQL for SQL Server instances under the hood.

### **How DMS works under the hood: Replication between Cloud SQL for SQL Server instances**

To leverage DMS effectively, it helps to understand its underlying replication mechanism. When migrating between Cloud SQL for SQL Server instances, DMS coordinates a synchronization process similar to native SQL Server log shipping.

![1](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_oV7twdV.max-1000x1000.png)

1. Initial full backup: It captures an initial full backup (.bak) of the selected user databases and restores them on the target instance.
2. Continuous log backups: It continuously captures and applies transaction log backups (.trn) to keep the target instance synchronized in near-real time.

Because synchronization occurs at the user database level, objects residing outside of it—such as logins, linked servers, and SQL Server Agent jobs—are not automatically replicated to the standby instance. Consequently, server-level objects must be migrated manually.

### **Disk shrinking with minimal downtime**

Using this continuous replication pipeline, you can reclaim unallocated storage without taking a lengthy maintenance window. Instead of shrinking the existing disk in place while the instance is offline, you migrate your workload to a newly provisioned Cloud SQL instance with a right-sized disk while your production application remains online.

![2](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_tYQzUPq.max-1000x1000.png)

**The DMS disk shrink workflow**

1. Provision a new target instance with a smaller, appropriately sized disk (leaving sufficient headroom for transaction logs and future data growth).
2. Start a [continuous DMS](https://docs.cloud.google.com/database-migration/docs/sqlserver/csql-sql-server-src-guide) job using your existing Cloud SQL instance as the source.
3. Let replication catch up while your production application runs uninterrupted.
4. Perform a brief cutover: Stop application traffic, let the final transaction log apply, promote the target instance in DMS, and repoint your application.

#### Comparison: Native shrink vs. DMS migration

![3](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_lOKgFLx.max-1000x1000.png)

As shown in the comparison above, because DMS migrates your workload to a new instance at the user-database level, a smooth cutover requires migrating your server-level objects and user mappings alongside your data. Let's look at the essential pre- and post-cutover steps to include in your runbook.

### **Pre and post-cutover essentials: Going beyond database replication**

#### Pre-cutover preparation: Migrating server-level objects

Because DMS operates at the user-database level, server-level objects are not automatically replicated. You will need to create them manually in the destination instance before the cutover.

* Script out logins from the source using [`sp_help_revlogin`](https://docs.cloud.google.com/sql/docs/sqlserver/export-logins) and recreate them on the target instance.

* SQL Server Agent jobs & Server-Level objects: Because DMS replicates databases rather than server instance state, objects outside user databases must be scripted from the source and deployed to the destination Cloud SQL instance. In SQL Server Management Studio (SSMS), connect to your source instance, navigate to the object in Object Explorer, right-click and select `Script [Object] as > CREATE To > New Query Window / File`:

  + SQL Server Agent jobs (`SQL Server Agent > Jobs`): Inspect generated scripts to ensure job steps do not reference on-premises file paths or unsupported OS dependencies.
  + Linked servers (`Server Objects > Linked Servers`): Follow the exact same scripting approach. Ensure you enable the `cloudsql.linked_servers` database flag on your Cloud SQL instance before deploying.
  + Extended events (`Management > Extended Events > Sessions`): Follow the same scripting approach.
* For TDE enabled instances, you will need to [export the TDE certificate](https://docs.cloud.google.com/sql/docs/sqlserver/use-tde#export-tde-certificate) from source and [import the TDE certificate](https://docs.cloud.google.com/sql/docs/sqlserver/use-tde#import-external-tde-certificate) to destination before.
* Instance Configurations (such as database flags, Active Directory, Entra ID configurations etc): These must be manually configured on the destination instance to exactly match the source settings.
* If using Polybase you will need to [re-encrypt DMK](https://docs.cloud.google.com/sql/docs/sqlserver/configure-external-data-sources#manage-the-dmk) for the database-scoped credentials to function correctly.

#### Post-cutover remediation: Resolving orphaned database users

Database users mapped to SQL Server logins that are either absent or misconfigured on a server instance are unable to authenticate. These are termed orphaned users. Because logins created on the destination instance will possess unique Security Identifiers (SIDs) that do not match the source SIDs preserved in your migrated databases, users will be orphaned by default. Addressing this requires manual re-mapping once the target database is brought online following the cutover.

* Detecting & re-mapping orphaned users: While using [sp\_help\_revlogin](https://docs.cloud.google.com/sql/docs/sqlserver/export-logins) preserves SIDs during login migration, creating logins on the destination instance via alternative methods generates new server-level SIDs. Because these differ from the source SIDs retained in the DMS-restored user databases, database users become orphaned after cutover and require re-mapping.

1. Detect orphaned users: Connect to each destination user database and run the diagnostic query from Microsoft's official [Troubleshoot Orphaned Users Guide](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/troubleshoot-orphaned-users-sql-server?view=sql-server-ver17#detect-orphaned-users):

code\_block
:   <ListValue: [StructValue([('code', "SELECT dp.type\_desc, dp.sid, dp.name AS user\_name\r\nFROM sys.database\_principals AS dp\r\nLEFT JOIN sys.server\_principals AS sp ON dp.sid = sp.sid\r\nWHERE sp.sid IS NULL AND dp.authentication\_type\_desc = 'INSTANCE';"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f85d7c3e7d0>)])]>

2. Fix orphaned users (`ALTER USER`): For each unlinked database user returned by the query, execute the following statement inside the context of that database to cleanly re-map the principal and its permissions to the new Cloud SQL server login:

code\_block
:   <ListValue: [StructValue([('code', 'ALTER USER [user\_name] WITH LOGIN = [login\_name];'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f85d7c3fed0>)])]>

### **Summary and next steps**

DMS is more than a one-time bridge from on-premises environments into Google Cloud — it is a versatile tool for day-two operations in the Cloud SQL engineer's toolkit. When strict production SLAs prevent you from taking lengthy maintenance windows for a native disk shrink, DMS provides a reliable, managed replication pipeline to right-size your storage footprint and reduce infrastructure costs with minimal downtime.

To get started with configuring Cloud SQL for SQL Server as a DMS source, [explore the official documentation](https://docs.cloud.google.com/database-migration/docs/sqlserver/csql-sql-server-src-guide). And if you're new to running SQL Server on Google Cloud, check out the [Cloud SQL for SQL Server introduction](https://docs.cloud.google.com/sql/docs/sqlserver/introduction).
