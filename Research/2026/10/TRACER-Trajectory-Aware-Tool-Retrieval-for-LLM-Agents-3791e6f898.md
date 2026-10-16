---
title: "TRACER: Trajectory-Aware Tool Retrieval for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21267"
tags: ["TRACER", "工具检索", "trie索引"]
---

# TRACER: Trajectory-Aware Tool Retrieval for LLM Agents

论文提出轨迹感知工具检索TRACER，工具选择准确率提升4.7点、输入token减少80%。

[阅读原文](https://arxiv.org/abs/2610.21267)

## 内容

arXiv:2610.21267v1 Announce Type: cross
Abstract: Modern agents select tools from registries, but exposing entire registries incurs high token costs and can impair selection as they grow. We present TRACER, a retrieval front-end that indexes observed tool-call sequences in a trie and ranks continuations using a learned blend of empirical and contextual priors. On a mixed retail-and-telecom $\tau^2$ environment, TRACER improves GPT-5.4's tool-selection accuracy by 4.7 points while reducing input tokens per step by 80%, exposing just 5 of 128 tools. In autonomous full-turn execution, it matches GPT-5.4's full-registry task success with 61% fewer input tokens per step. Across six environments and four models, TRACER improves tool-selection accuracy over full-registry selection in 21 of 24 model-environment pairs, with average gains of 6 to 10 points; the three exceptions trail by at most 2.2. We analyze failures in both regimes to identify directions for future work.
