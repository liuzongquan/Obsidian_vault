---
title: "It Takes Two: Complementary Self-Distillation for Contextual Integrity in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20258"
tags: ["SELFCI", "上下文完整性", "自蒸馏"]
---

# It Takes Two: Complementary Self-Distillation for Contextual Integrity in LLMs

用两个反向KL自蒸馏解耦信息抑制与任务求解，隐私-效用权衡优于GRPO等基线且无需外部监督。

[阅读原文](https://arxiv.org/abs/2605.20258)

## 内容

arXiv:2605.20258v2 Announce Type: replace-cross
Abstract: Contextual Integrity (CI) defines privacy not merely as keeping information hidden, but as governing information flows according to the norms of a given context. As large language models are increasingly deployed as personal agents handling sensitive workflows, adhering to CI becomes critical. However, even frontier models remain unreliable in making disclosure decisions, and existing mitigation strategies often degrade underlying task performance. To overcome this privacy-utility trade-off, we propose SELFCI, a complementary self-distillation framework that decouples information suppression from task resolution. SELFCI jointly optimizes two independent reverse KL divergences over distinct teacher distributions derived from feedback: one encourages preserving task-relevant information for utility, while the other enforces minimal and appropriate disclosure. This complementary formulation induces a Product-of-Experts (PoE) target, aligning the policy with the intersection of capability and privacy requirements. Empirical evaluations demonstrate that SELFCI, without relying on costly external supervision, consistently outperforms competitive baselines such as online reinforcement learning algorithms (e.g., GRPO). These trends further extend to out-of-domain settings involving agentic workflows and accumulated private context, suggesting that SELFCI provides a practical path toward CI alignment.
