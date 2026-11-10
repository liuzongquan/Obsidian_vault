---
title: "The Truth Beneath the Tokens: Prompt-Space Recovery of Knowledge Edits in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10450"
tags: ["Memento", "模型编辑审计", "提示空间恢复"]
---

# The Truth Beneath the Tokens: Prompt-Space Recovery of Knowledge Edits in Language Models

提出纯输入空间的提示恢复机制Memento，从编辑后模型恢复80.07%的被编辑事实，未编辑模型事实召回提升53.9%。

[阅读原文](https://arxiv.org/abs/2611.10450)

## 内容

arXiv:2611.10450v1 Announce Type: cross
Abstract: Model editing provides an efficient way to update factual knowledge in transformer models. Recent approaches reverse edits by modifying, masking, or decomposing model weights, but make recovery dependent on weight-space interventions. We instead show that pre-edit knowledge can be recovered through input-space interventions alone, without modifying the edited model's weights. We introduce Memento, a prompt-space mechanism for auditing residual knowledge that learns a reusable recovery signal to steer an edited model toward its pre-edit response. Memento supports both continuous recovery prefixes and discrete textual prompts for standard text interfaces. Across three LLMs and five editing techniques, Memento recovers 80.07% of held-out edited facts, achieving a 9.58% relative improvement over baselines, suggesting that editing may suppress the facts without fully eliminating their recoverability. We further investigate whether prompt-space recovery extends beyond model editing. On pristine, unedited LLMs, Memento improves average factual recall by 53.9% relative to standard inference. These results demonstrate the potential of prompt-space recovery for auditing residual knowledge in edited models and investigating the gap between factual knowledge and its accessibility during inference. We will release our source code.
