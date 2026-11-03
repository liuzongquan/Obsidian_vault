---
title: "GRIPS: An Empirical Study of Pre-SQL Grounding Information for SQL Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02314"
tags: ["GRIPS", "Text-to-SQL", "问题接地"]
---

# GRIPS: An Empirical Study of Pre-SQL Grounding Information for SQL Generation

将问题接地与SQL生成分离，20个设置中18个提升，平均准确率+11.8点、token降47.8%。

[阅读原文](https://arxiv.org/abs/2611.02314)

## 内容

arXiv:2611.02314v1 Announce Type: new
Abstract: Text-to-SQL systems answer natural language questions over structured data, but can fail before SQL generation by linking question mentions to the wrong table, column, value, or relation. Even valid SQL can then return an incorrect answer. This raises a central question: What pre-SQL information helps a SQL generator, and when does additional information cease to help? We investigate this question on TempTabQA-C and BIRD. Among the audited SQL Static failures, grounding errors form the largest category on both benchmarks. We introduce GRIPS (Grounding Representation and Input Processing for SQL generation), a three-stage method that derives structured pre-SQL information to make these decisions explicit before query generation. Across GPT-5-nano and Llama-70B, GRIPS-Adaptive improves over SQL Static in 18 of 20 settings, with an average accuracy gain of 11.8 percentage points, while reducing model-call token usage by 47.8%. Our controlled analysis shows which grounding information can improve SQL generation, whereas adding more pre-SQL information does not consistently help. By separating question-input grounding from SQL generation, GRIPS makes text-to-SQL more accurate, efficient, and easier to diagnose.
