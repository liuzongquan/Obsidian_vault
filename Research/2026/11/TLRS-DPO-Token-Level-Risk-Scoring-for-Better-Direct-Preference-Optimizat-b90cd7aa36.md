---
title: "TLRS-DPO: Token-Level Risk Scoring for Better Direct Preference Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11232"
tags: ["TLRS-DPO", "token级风险", "偏好优化"]
---

# TLRS-DPO: Token-Level Risk Scoring for Better Direct Preference Optimization

提出TLRS-DPO，将策略与参考模型对数比转为token级风险分数并自适应筛选高风险token，提升对齐与安全性。

[阅读原文](https://arxiv.org/abs/2611.11232)

## 内容

arXiv:2611.11232v1 Announce Type: cross
Abstract: Direct Preference Optimization (DPO) is a simple and widely used alternative to RLHF for aligning large language models (LLMs), but its sequence-level objective cannot precisely locate or suppress the local patterns that make an otherwise acceptable response unsafe or undesirable. We propose TLRS-DPO (Token-Level Risk Scoring for Better Direct Preference Optimization), which augments DPO with fine-grained token-level control while remaining fully offline and reference-based. TLRS-DPO introduces a token-level robust compensation term that converts the policy-reference log-ratio on rejected responses into localized risk scores, a curriculum-style schedule that gradually increases the strength of this compensation during training, and a risk-adaptive screening mechanism that selectively penalizes only high-risk tokens instead of entire sequences. This design bridges sequence-level preference fitting and token-level behavior control, and can be implemented as a drop-in modification to standard DPO trainers. Empirically, TLRS-DPO improves alignment quality and safety-relevant behavior with minimal impact on helpfulness compared to strong DPO baselines.
