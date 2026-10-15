---
title: "RouteWeaver: Weaving Mode Selection and Execution into Unified LLM Routing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19705"
tags: ["RouteWeaver", "LLM路由", "COMET-GRPO"]
---

# RouteWeaver: Weaving Mode Selection and Execution into Unified LLM Routing

提出统一路由框架RouteWeaver与COMET-GRPO训练方法，联合学习路由模式选择与模式内模型选择，平均准确率61.4%，比最强基线相对提升11.03%。

[阅读原文](https://arxiv.org/abs/2610.19705)

## 内容

arXiv:2610.19705v1 Announce Type: new
Abstract: LLM routing dynamically selects and coordinates heterogeneous language models across diverse tasks. However, existing approaches are largely built around a predefined execution paradigm, such as single-round, multi-round, or agentic routing, which fixes how model calls are organized and limits adaptation to different query needs. We propose RouteWeaver, a unified routing framework that integrates these routing modes within a single LLM policy, jointly learning which mode to use and how to select models within that mode. To jointly optimize mode selection and within-mode execution, we develop COMET-GRPO (COordinated Mode-Execution Training), which decouples the trajectory-level advantage into separate signals for mode selection and within-mode execution, enabling more targeted credit assignment to each decision level. We further introduce progressive exploration, which gradually shifts training from externally assigned modes to autonomous selection, so that the router first learns how to execute each mode before deciding when to use it. We evaluate RouteWeaver across mathematics, coding, knowledge, logical reasoning, and factual recall. RouteWeaver achieves an average accuracy of 61.4%, an 11.03% relative improvement over the strongest baseline, and outperforms all compared baselines in each of the five domains. Ablations show that both COMET-GRPO and progressive exploration are important for adaptive routing; without progressive exploration, the routing policy collapses entirely to single-round execution.
