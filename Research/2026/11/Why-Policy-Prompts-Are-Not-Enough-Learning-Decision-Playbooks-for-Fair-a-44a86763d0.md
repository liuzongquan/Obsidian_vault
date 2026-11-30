---
title: "Why Policy Prompts Are Not Enough: Learning Decision Playbooks for Fair and Auditable LLM Governance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36355"
tags: ["LEDGER", "决策手册", "政策治理"]
---

# Why Policy Prompts Are Not Enough: Learning Decision Playbooks for Fair and Auditable LLM Governance

提出LEDGER框架，从训练错误学习可审计决策手册，提升政策执行F1并降低误报。

[阅读原文](https://arxiv.org/abs/2611.36355)

## 内容

arXiv:2611.36355v1 Announce Type: cross
Abstract: Large language models (LLMs) are widely used to enforce written policies in content moderation, legal compliance, and safety governance. In practice, practitioners place the official policy document directly into the model's Policy Prompt and run a frozen Evaluation Model as a zero-shot classifier. However, high-level policy text leaves real-world edge cases, dialect nuances, and statutory exceptions underspecified, leading to low accuracy and high false-positive rates on protected subgroups and compliant edge cases. We introduce LEDGER, an automated framework that keeps the official Policy Prompt frozen while learning a compact, auditable Decision Playbook from training errors. Within each policy section, LEDGER organizes rules into a two-tier decision list that checks safe-harbor exceptions before violation criteria, iteratively refining rules so they fix boundary errors without overturning predictions the base policy already got right. Across HateXplain, Social Bias Frames (SBIC.v2), and LexGLUE Unfair-ToS, learned Decision Playbooks improve single-pass Macro-F1 by $4.2$ to $11.1$ points over the base Policy Prompt while reducing subgroup false-positive rates by up to $24.1$ percentage points, and transfer zero-shot across unseen Evaluation Models.
