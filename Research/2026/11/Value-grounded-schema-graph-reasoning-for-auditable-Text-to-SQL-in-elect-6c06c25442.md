---
title: "Value-grounded schema-graph reasoning for auditable Text-to-SQL in electronic medical records"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37363"
tags: ["VGSG-CoT", "Text-to-SQL", "电子病历"]
---

# Value-grounded schema-graph reasoning for auditable Text-to-SQL in electronic medical records

提出值接地的schema图思维链Text-to-SQL框架，MIMICSQL上1.5B与7B生成器执行准确率分别达0.943与0.956。

[阅读原文](https://arxiv.org/abs/2611.37363)

## 内容

arXiv:2611.37363v1 Announce Type: new
Abstract: Electronic medical records (EMRs) store longitudinal patient data in relational databases, which are queried with structured query language (SQL), a language unfamiliar to most clinicians. While large language models (LLMs) can generate SQL from natural language questions, clinicians without SQL expertise still lack the means to audit how a generated query is grounded. We therefore address this gap with VGSG-CoT (Value-Grounded Schema-Graph Chain-of-Thought), a knowledge-grounded Text-to-SQL framework whose explicit chain of thought (CoT) exposes table, column, value, join, and aggregation decisions as auditable steps. Because explicit CoT can degrade accuracy in compact models, VGSG-CoT couples the CoT with a grounded evidence module (GEM) that retrieves value- and schema-level evidence from the database, and leverages grounded CoT distillation to train 1.5B and 7B generators that jointly produce the CoT and SQL. On MIMICSQL, VGSG-CoT achieves execution accuracies of 0.943 and 0.956 using the 1.5B and 7B generators, respectively, while the reasoning steps remain consistent with the final SQL. These results indicate that database-grounded evidence can offset the accuracy cost of explicit reasoning and enable auditable decision support for EMRs.
