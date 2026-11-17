---
title: "What's new in Azure DocumentDB at Microsoft Ignite 2026"
source: "Microsoft for Developers"
category: "技术工程"
score: 68
published: "2026-11-18T02:33:37+08:00"
link: "https://devblogs.microsoft.com/documentdb/whats-new-azure-documentdb-ignite-2026"
tags: ["Azure DocumentDB", "Ignite 2026", "MongoDB兼容"]
---

# What's new in Azure DocumentDB at Microsoft Ignite 2026

Azure DocumentDB在Ignite 2026公布开发者生产力、AI搜索、扩展性与部署灵活性四方面更新，并宣布VS Code扩展正式可用。

[阅读原文](https://devblogs.microsoft.com/documentdb/whats-new-azure-documentdb-ignite-2026)

## 内容

At [Microsoft Ignite 2026](https://ignite.microsoft.com/en-US/home), we're introducing new Azure DocumentDB capabilities that help developers accelerate application development, build intelligent search experiences, scale MongoDB-compatible workloads, and deploy DocumentDB across more environments.
[Azure DocumentDB](https://azure.microsoft.com/en-us/products/documentdb) is Microsoft's fully managed, MongoDB-compatible database service, built on the [open-source DocumentDB project](https://documentdb.io) governed by the Linux Foundation. It brings together familiar MongoDB development tools, flexible document data models, and enterprise capabilities for modern applications.
This year's announcements focus on four areas: **developer productivity, AI-powered search, scalability and security, and deployment flexibility.**

## **Accelerate development**

Developers need fast access to database environments and familiar tools for building, querying, and optimizing applications. Two updates make it easier to move from development to production.

* **DocumentDB extension for Visual Studio Code (generally available):** Develop and manage MongoDB-compatible databases directly in VS Code using this free, open-source extension. Browse collections, execute queries with the integrated Interactive Shell or Query Playground, inspect execution plans with Query Insights, and manage indexes without switching tools. Connect to Azure DocumentDB, open-source DocumentDB, and other MongoDB-compatible databases. [Learn more.](https://microsoft.github.io/vscode-documentdb/)
* **Near instant clusters for Azure DocumentDB (generally available):** Provision Azure DocumentDB clusters in the M10 through M30 compute tiers in near real time. Reduce setup delays for development, testing, and production workloads, and enable faster iteration for developers and AI coding agents that need database environments on demand. [Learn more.](https://aka.ms/azure-documentdb-instant-clusters)

Together, these capabilities streamline database development and help teams spend less time configuring environments and more time building applications.

## **Build intelligent applications with AI-powered search**

Applications increasingly need to retrieve information based on relevance, not just exact field values. Azure DocumentDB already supports vector search, and we're expanding its search capabilities with full-text retrieval.

* **Full-text search in Azure DocumentDB (public preview):** Build keyword-search experiences using BM25 relevance ranking, fuzzy matching, phrase and proximity search, and relevance scores. Developers can create search indexes and use the MongoDB-compatible $search aggregation stage to retrieve and rank relevant documents. Combined with existing vector-search capabilities, full-text search provides additional options for product discovery, knowledge-base retrieval, and retrieval-augmented generation (RAG). [Learn more.](https://aka.ms/FTSdocumentdb)

With full-text and vector search available alongside document data, developers have more options for building intelligent retrieval experiences without maintaining a separate search infrastructure.

## **Scale with confidence**

As workloads grow, developers need to distribute queries efficiently and control access to data without adding unnecessary application complexity.

* **Azure DocumentDB Elasticity: Query from any node (generally available):** In multi-shard clusters, queries can be submitted to any node. Each node can process requests locally or route them to the appropriate shards, including gathering results from multiple shards when needed. This distributes query-routing responsibilities across the cluster and simplifies access to horizontally scaled workloads. [Learn more.](https://aka.ms/azure-documentdb-query-from-anynode)
* **Fine-grained role-based access control for databases and collections (public preview):** Define custom roles with permissions scoped to individual databases or collections rather than relying only on cluster-level access. Grant applications and users the specific data privileges they need, helping enforce least-privilege security across workloads. [Learn more.](https://aka.ms/documentdb-role-based-access-control)

These updates help developers and database administrators scale their applications while maintaining control over query execution and data access.

## **Build and deploy with flexibility**

Not every application can run entirely in a public cloud. Organizations may need to keep workloads close to existing systems, meet data-location requirements, or operate across hybrid and multicloud environments.
The open-source [DocumentDB project](https://documentdb.io) provides a MongoDB-compatible foundation that can run beyond the fully managed Azure DocumentDB service.
At Ignite, we're introducing two additional deployment options:

* **DocumentDB enabled by Azure Arc (public preview):** Deploy open-source DocumentDB on supported Azure Arc-enabled Kubernetes clusters across on-premises, edge, and multicloud environments. Use MongoDB-compatible APIs and tools while leveraging Azure Arc for management and governance of the underlying Kubernetes infrastructure. [Learn more.](https://aka.ms/DocumentDBARC)
* **DocumentDB on Azure Local (public preview):** Run DocumentDB on customer-owned infrastructure powered by Azure Local. Keep document workloads close to applications and data to address latency, data-locality, and operational requirements in datacenters, retail locations, and industrial environments. [Learn more.](https://aka.ms/DocumentDBAzureLocal)

These options extend the reach of the open-source DocumentDB ecosystem, giving developers more flexibility in where they deploy MongoDB-compatible workloads.

## **Connect with us at Microsoft Ignite 2026**

Want to dive deeper into these capabilities?
Join the Azure DocumentDB team at Microsoft Ignite to explore what's new, learn about real-world application scenarios, and connect with the engineers building these features.

## **Don't miss our Azure DocumentDB breakout session:**

[**BRK375 | Migrate and modernize MongoDB applications with Azure DocumentDB**](https://ignite.microsoft.com/en-US/sessions/1787856630208001ERlU-1791588285982001CQ6O?source=sessions)**Thursday, November 19 | 2:45–3:30 PM PT**Learn how to migrate existing MongoDB applications to Azure DocumentDB, from assessing compatibility and moving data to validating application behavior and optimizing for production, while preserving investments in familiar MongoDB drivers and tools.
Whether you're attending in person or participating online, explore the available [Ignite sessions](https://ignite.microsoft.com/en-US/sessions) and connect with the DocumentDB community.

## **Get started with Azure DocumentDB**

Whether you're modernizing an existing MongoDB application, building an AI-powered experience, or evaluating new deployment options, these updates give you more ways to build with DocumentDB.
Explore the [Azure DocumentDB documentation](https://learn.microsoft.com/en-us/azure/documentdb/) to get started, connect your applications, and learn more about the latest capabilities.
We're looking forward to seeing what you build!
