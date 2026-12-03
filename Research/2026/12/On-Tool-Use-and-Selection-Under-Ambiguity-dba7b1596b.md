---
title: "On Tool Use and Selection Under Ambiguity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03203"
tags: ["工具调用", "文档缺失", "歧义"]
---

# On Tool Use and Selection Under Ambiguity

构造文档缺失的工具调用任务量化模型性能上限，前沿模型接近上限但复杂函数仍拖累表现。

[阅读原文](https://arxiv.org/abs/2612.03203)

## 内容

arXiv:2612.03203v1 Announce Type: new
Abstract: Large Language Models (LLMs) saturate tool-use benchmarks, and everyday use is now commonplace. However, some practical frustrations remain: For tools with sparse documentation or undocumented tacit knowledge, performance lags. We hypothesize that models fully leverage the provided tool documentation, and that gaps in performance, even in difficult environments, correspond exactly to the missing information. Using simple data-retrieval settings, we introduce tool calling tasks where critical information is removed from the tool documentation, allowing us to form expected ceilings of model performance and to quantify when automatic documentation exploration methods successfully recover this information. Supporting our hypothesis, (1) frontier LLMs perform near this ceiling at different levels of ambiguity. Against it, (2) more complex functions impair performance even when documented, and models sometimes ignore documented parameter constraints. The exploration result is mixed: (3) frontier models can recover missing documentation, but only with high reasoning effort.
