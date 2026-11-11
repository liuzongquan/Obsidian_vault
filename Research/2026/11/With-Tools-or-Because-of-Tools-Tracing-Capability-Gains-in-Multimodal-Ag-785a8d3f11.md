---
title: "With Tools or Because of Tools? Tracing Capability Gains in Multimodal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02357"
tags: ["多模态Agent", "工具调用", "能力归因"]
---

# With Tools or Because of Tools? Tracing Capability Gains in Multimodal Agents

分析Thyme与DeepEyesV2发现工具调用总体增益有限，93%-96%工具解出题目无工具也能解出。

[阅读原文](https://arxiv.org/abs/2606.02357)

## 内容

arXiv:2606.02357v3 Announce Type: replace-cross
Abstract: Tool-augmented multimodal agents show strong benchmark gains, often taken as evidence that agents have learned to use tools. We argue that this interpretation can be premature: a tool-call trace alone does not show whether the tool supplied answer-critical information. We study two representative ``thinking with images'' agents, Thyme and DeepEyesV2, across real-world understanding, OCR, chart understanding, and mathematical reasoning. Each agent is compared with its Tool-Free counterpart and with a Pure-Text Reasoner trained from the same source pool without tool-calling trajectories. Tool access yields little consistent aggregate improvement, does not reliably reduce generated-token cost, and leaves only a small tool-only solved set: 93% of DeepEyesV2's tool-solved problems and 96% of Thyme's are also solved by at least one non-tool setting. Mechanism ablations further show that the full tool-use loop does not consistently outperform either the tool-call format or the returned execution result alone. In the settings we study, the analyzed agents appear to learn tool-calling patterns more reliably than tool-contributed capabilities, suggesting that evaluation should distinguish tool availability from whether tools actually expand what agents can solve.
