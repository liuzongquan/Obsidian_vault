---
title: "Evaluating Customer Simulators: How Well Do They Mimic Humans?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41302"
tags: ["客户模拟器", "Qwen2.5-0.5B", "C2ST"]
---

# Evaluating Customer Simulators: How Well Do They Mimic Humans?

用真实客服对话微调小型模型模拟客户，Qwen2.5-0.5B-Instruct在真实度和人类评审上优于gpt-4o-mini。

[阅读原文](https://arxiv.org/abs/2611.41302)

## 内容

arXiv:2611.41302v1 Announce Type: new
Abstract: We study the ability of fine-tuned small language models (SLMs) to simulate both realistic customer turns and entire conversations in a technical support messaging setting. To this end, we conduct experiments on a real customer-assistant conversations dataset, training SLM-based simulators from different families. We evaluate the simulators at both the turn and conversation levels, via a variety of metrics: Classifier Two-Sample Test (C2ST), text-generation metrics, LLM-as-a-judge and human evaluation of coherence and realism. We find that fine-tuned SLMs ($\le$1B parameters) are able to mimic real customer conversations better than \textit{gpt-4o-mini}, in particular, \textit{Qwen2.5-0.5B-Instruct} outperforms all the others in terms of realism according to C2ST metrics and human annotators. Interestingly, Transformer-based C2ST aligns reasonably well with human judgement in this setting, yielding the same top- and bottom-ranked models. However, identifying relevant and reliable metrics for evaluating simulators is still challenging.
