---
title: "Diagnosing and Mitigating Context Rot in Long-horizon Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.29718"
tags: ["上下文腐化", "深度搜索", "并行采样"]
---

# Diagnosing and Mitigating Context Rot in Long-horizon Search

系统研究长上下文搜索中的context rot，识别出模型在远未耗尽窗口时就给出不确定错误答案的失败模式，并评估七类缓解方法与过滤策略带来2.6-4.9%增益。

[阅读原文](https://arxiv.org/abs/2606.29718)

## 内容

arXiv:2606.29718v3 Announce Type: replace-cross
Abstract: Extensive context has become the norm as Large Language Models (LLMs) are increasingly deployed in long-horizon search tasks. The concern that increasing context length degrades model capabilities, known as context rot, has become a widely recognized issue for these applications. However, in deep search scenarios, it remains unclear how models actually fail under extensive context, and to what extent existing methods can mitigate such failures. Through a systematic study of four flagship models across three benchmarks, we identify a previously overlooked phenomenon: under extensive context, models give up or provide uncertain incorrect answers long before exhausting the context window. We refer to these two failure modes as inconclusive search failures. We show that these are common failure modes even for easy and moderately difficult queries, suggesting premature termination on queries that the model is capable of solving. Based on these findings, we revisit methods to mitigate context rot, including context management and parallel sampling. For context management, we analyze seven methods across three categories and show that they are inherently test-time scaling strategies that redirect models from inconclusive search failures toward further exploration by decreasing the peak context length. We also provide model-dependent principles for method selection. For parallel sampling, we develop a behavior-aware filtering strategy and observe a performance gain of 2.6% to 4.9% across three aggregation methods.
