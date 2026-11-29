---
title: "Pinecone Introduces Open Source Vector Search Extension for PostgreSQL"
source: "InfoQ"
category: "行业资讯"
score: 72
published: "2026-11-29T16:08:00+08:00"
link: "https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["pg_pinecone", "RaBitQ量化", "pgvector"]
---

# Pinecone Introduces Open Source Vector Search Extension for PostgreSQL

Pinecone开源PostgreSQL扩展pg_pinecone，为pgvector列提供IVF加RaBitQ量化的向量检索，支持边检索边过滤。

[阅读原文](https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/pinecone-postgresql-vector/en/headerimage/generatedHeaderImage-1794852803545.jpg)

Pinecone has announced pg\_pinecone, an open source PostgreSQL extension that adds vector search to existing pgvector columns without requiring a Pinecone account. Its native engine uses an IVF index with RaBitQ quantization and applies filters during search rather than after candidate retrieval, addressing a limitation of pgvector's HNSW approach for selective queries.

*By Renato Losio*
