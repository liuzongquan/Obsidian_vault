---
title: "Reliable Text-to-SQL in Resource-Constrained Settings with Small LLMs via Iterative Retry Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17305"
tags: ["小模型Text-to-SQL", "迭代重试", "Spider"]
---

# Reliable Text-to-SQL in Resource-Constrained Settings with Small LLMs via Iterative Retry Workflows

在受控推理预算下评估1B-8B开源模型Text-to-SQL，提出三种轻量重试工作流，以少量额外推理调用提升端到端成功率。

[阅读原文](https://arxiv.org/abs/2610.17305)

## 内容

arXiv:2610.17305v1 Announce Type: new
Abstract: Large Language Models (LLMs) have recently improved Text-to-SQL generation, but their computational cost can hinder deployment in resource-constrained settings. This paper evaluates the Text-to-SQL capabilities of small and medium open-source LLMs (1B-8B parameters) under a controlled inference budget, focusing on how model specialization and prompt formulation affect performance. Using the Spider benchmark, we compare multiple prompt representations and assess the accuracy of generated queries. Our results show that SQL-specialized models are consistently more reliable than general-purpose and chat-oriented models at small scales, and that performance can vary substantially depending on the prompt used. To reduce this variability without resorting to larger models, we introduce three lightweight inference workflows that automatically retry with alternative prompts and/or models when failures occur, including an optional syntax-correction step. These workflows significantly improve end-to-end success rates, with a trade-off in additional inference calls. These results demonstrate a practical path to stronger Text-to-SQL performance with small LLMs, by trading modest additional inference cost for higher reliability.
