---
title: "MADRA: Multi-Agent Debate for Risk-Aware Embodied Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.21460"
tags: ["MADRA", "多智能体辩论", "安全规划"]
---

# MADRA: Multi-Agent Debate for Risk-Aware Embodied Planning

提出免训练多智能体辩论架构MADRA，引入批判智能体与SafeAware-VH基准，不安全任务拒绝率超90%。

[阅读原文](https://arxiv.org/abs/2511.21460)

## 内容

arXiv:2511.21460v2 Announce Type: replace
Abstract: Large Language Models (LLMs) exhibit impressive reasoning capabilities but often suffer from "Embodied Semantic Hallucinations" - generating plans that are semantically fluent but physically unsafe due to a lack of grounded common sense. Existing safety alignment methods, such as RLHF or naive safety prompting, typically fall into a "Safety-Utility Trade-off," resulting in severe over-rejection of benign household instructions. To address this, we propose MADRA (Multi-Agent Debate for Risk Awareness), a training-free cognitive architecture that mimics System-2 deliberation. MADRA introduces a meta-cognitive Critical Agent that evaluates peer debates using a structured argumentation framework derived from the Toulmin Model, effectively mitigating the "herd mentality" in multi-agent systems. We also introduce SafeAware-VH, a benchmark featuring adversarial safe instructions designed to probe agents' sensitivity to physical risks. Extensive experiments demonstrate that MADRA breaks the Pareto frontier, achieving over 90% rejection of unsafe tasks while maintaining high utility, significantly outperforming standard Chain-of-Thought and single-agent reflection baselines.
