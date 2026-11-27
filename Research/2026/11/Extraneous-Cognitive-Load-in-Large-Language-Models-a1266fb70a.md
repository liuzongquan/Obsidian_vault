---
title: "Extraneous Cognitive Load in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33197"
tags: ["CogLoadBench", "认知负荷", "ELS"]
---

# Extraneous Cognitive Load in Large Language Models

提出CogLoadBench与无关负荷评分ELS，系统隔离呈现方式对大模型推理准确率的影响。

[阅读原文](https://arxiv.org/abs/2611.33197)

## 内容

arXiv:2611.33197v1 Announce Type: cross
Abstract: Cognitive Load Theory (CLT) shows that human problem-solving is affected by both intrinsic load, arising from task difficulty, and extraneous load, arising from how task information is presented. Large language models (LLMs) show analogous effects: presentation alone can affect model performance, but these effects have not yet been systematically isolated from task difficulty. To address this gap, we introduce CogLoadBench, a controlled benchmark that varies five CLT-inspired presentation factors across three reasoning task families. Across models, we find that higher extraneous load conditions often reduce accuracy by either adding competition or complicating the reasoning path. To support diagnosis and mitigation of load-related effects, we propose the Extraneous Load Score (ELS), a prompt-time metric computed from activations that estimates a model's extraneous load, and show that it generalizes across reasoning task types and load levels. We further show that shifting model representations toward lower-load directions at inference time can improve average model performance without changing prompt content.
