---
title: "A Text-to-SQL Benchmark for Official Statistics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32646"
tags: ["LOCuST", "Text-to-SQL", "官方统计"]
---

# A Text-to-SQL Benchmark for Official Statistics

提出LOCuST基准，将荷兰统计局两千余张表与语义知识图谱配对，并引入observation F1指标，评测显示现有LLM难以正确生成SQL。

[阅读原文](https://arxiv.org/abs/2611.32646)

## 内容

arXiv:2611.32646v1 Announce Type: new
Abstract: Official statistics are critical datasets for a wide variety of actors, including policymakers and businesses. For providers of official statistics, improving accessibility, governance, and disclosure of their data is of key importance. This can be improved by providing question-answering systems based on text-to-SQL approaches. However, existing text-to-SQL benchmarks do not resemble this setting. Official statistics are published as open-domain catalogs of thousands of wide tables whose columns and values are codes, and whose meaning is recorded in separate metadata rather than in a relational schema. To address this gap, we introduce LOCuST, a text-to-SQL benchmark that pairs over two thousand English and Dutch tables from Statistics Netherlands with a semantic knowledge graph. The graph describes the tables, measures, and dimension codes through labels, definitions, hierarchies, and units, and is the external knowledge a system needs to find the right tables and ground a question in the right codes. The benchmark includes expert-annotated questions for different query and aggregation types, including raw value retrieval, summations, proportion calculations, and joins. Alongside standard evaluation measures, we introduce an observation F1 metric that measures how close a query is to the ground truth even when the answers are different. We evaluate a variety of state-of-the-art LLMs and find that they struggle to write SQL that answers the questions correctly.
