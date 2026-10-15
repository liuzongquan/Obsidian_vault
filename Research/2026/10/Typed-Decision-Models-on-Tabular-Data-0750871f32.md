---
title: "Typed Decision Models on Tabular Data"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19536"
tags: ["类型化决策模型", "表格数据", "鲁棒性重写"]
---

# Typed Decision Models on Tabular Data

研究类型化决策模型在表格数据上的行分类、事实核查与异常检测，与三个LLM对比发现其性能相当且成本更低、对问题改写更鲁棒，但对表格组织方式均不鲁棒。

[阅读原文](https://arxiv.org/abs/2610.19536)

## 内容

arXiv:2610.19536v1 Announce Type: new
Abstract: Typed decision models are language models that answer a question with a fixed set of possible answers by returning a probability for each answer instead of generating text. We study them on tabular data and compare four decision models with three large language models (LLMs) on row classification, fact verification and anomaly detection. Every request is sent in its original form and under 21 types of rewrite that keep its content, such as renaming the options or writing the table in another format. The decision models perform as well as the LLMs at a lower cost. Three of them are also far more robust to how the question is formulated. No model we test is robust to how the table is organized. For every model, at least a third of the row decisions change under some rewrite of the table or the question. The decisions to which a decision model gives low probability are the ones most likely to change. Decision models are a practical choice for tabular decisions, but their robustness remains an open problem.
