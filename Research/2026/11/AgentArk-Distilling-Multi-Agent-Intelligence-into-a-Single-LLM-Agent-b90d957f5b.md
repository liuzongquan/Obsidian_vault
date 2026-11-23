---
title: "AgentArk: Distilling Multi-Agent Intelligence into a Single LLM Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.03955"
tags: ["AgentArk", "多智能体蒸馏", "单模型"]
---

# AgentArk: Distilling Multi-Agent Intelligence into a Single LLM Agent

提出AgentArk，将多智能体辩论动态蒸馏进单模型权重，兼顾推理性能与效率。

[阅读原文](https://arxiv.org/abs/2602.03955)

## 内容

arXiv:2602.03955v4 Announce Type: replace
Abstract: While large language model (LLM) multi-agent systems achieve superior reasoning performance through iterative debate, practical deployment is limited by their high computational cost and error propagation. This paper proposes AgentArk, a novel framework to distill multi-agent dynamics into the weights of a single model, effectively transforming explicit test-time interactions into implicit model capabilities. This equips a single agent with the intelligence of multi-agent systems while remaining computationally efficient. Specifically, we investigate three hierarchical distillation strategies across various models, tasks, scaling, and scenarios: reasoning-enhanced fine-tuning; trajectory-based augmentation; and process-aware distillation. By shifting the burden of computation from inference to training, the distilled models preserve the efficiency of one agent while exhibiting strong reasoning and self-correction performance of multiple agents. They further demonstrate enhanced robustness and generalization across diverse reasoning tasks. We hope this work can shed light on future research on efficient and robust multi-agent development. Our code is at https://github.com/AIFrontierLab/AgentArk.
