---
title: "Schema-Free Text-to-SQL: Learning Enterprise Database Structure from Query Logs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33946"
tags: ["Text-to-SQL", "查询日志", "GraphRAG"]
---

# Schema-Free Text-to-SQL: Learning Enterprise Database Structure from Query Logs

论文提出无需schema文档的Text-to-SQL框架，从历史查询日志构建知识图谱并做实体驱动GraphRAG检索，在Beaver上执行有效率95.7%，远高于嵌入检索的60.8%。

[阅读原文](https://arxiv.org/abs/2610.33946)

## 内容

arXiv:2610.33946v1 Announce Type: new
Abstract: Text-to-SQL systems achieve remarkable accuracy on academic benchmarks, yet performance drops dramatically in enterprise deployments. This gap stems from a fundamental assumption: existing approaches require complete schema documentation, but enterprise databases typically lack comprehensive documentation, featuring cryptic naming and implicit relationships. We present the first text-to-SQL framework that operates without schema documentation, instead learning database structure from historical query logs. Query logs encode implicit structural knowledge: which tables are queried together, how they join, and what columns map to business concepts. We construct a knowledge graph from parsed query patterns and introduce entity-driven GraphRAG retrieval that grounds user questions in domain terminology rather than relying solely on embedding similarity. Validated on both an industrial deployment with expert evaluation and the Beaver benchmark, our approach substantially outperforms similarity-based retrieval methods, the dominant industry approach, in both executability and answer quality. On Beaver, we achieve 95.7% execution validity compared to 60.8% for embedding-based retrieval, with expert data engineers preferring our system 70% to 10% on internal deployment. Our work demonstrates that text-to-SQL can operate effectively in schema-ambiguous enterprise environments, enabling natural language database interfaces "in the wild".
