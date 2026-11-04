---
title: "CogniLife: Continuous Cognitive Distillation for Deployed Multi-Expert Agent Marketplaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04483"
tags: ["CogniLife", "专家市场", "认知蒸馏"]
---

# CogniLife: Continuous Cognitive Distillation for Deployed Multi-Expert Agent Marketplaces

提出CogniLife面向多专家智能体市场的持续认知蒸馏设计，ProfyBench-v1均分4.65/5。

[阅读原文](https://arxiv.org/abs/2611.04483)

## 内容

arXiv:2611.04483v1 Announce Type: new
Abstract: Multi-expert agent marketplaces -- where creators publish domain-specific AI experts for end users to consult -- are an emerging deployment pattern for language technology. A published expert can receive many requests yet little evidence about its creator, who remains active elsewhere: the cold-expert problem. We frame continuous cognitive distillation as converting attributed creator observations into revisable decision rules, communication patterns, and domain procedures. CogniLife proposes a cross-expert attribution design for this problem, with Creator Profiles for transferable creator patterns and Expert Journals for listing-specific knowledge; this design is not yet implemented or evaluated. A deployed platform partially realizes the surrounding lifecycle through creator-authorized authoring, capability-owned proposal filtering, and reversible consolidation of eligible owner-scoped memory. On ProfyBench-v1, an 85-task offline benchmark built from replay seeds and controlled internal tests, the Profy Full configuration as a whole achieves a mean overall score of 4.65/5 from the primary LLM judge, compared with 4.01 for Raw LLM and 4.28 for Expert Prompt, with the largest gains in completeness, specificity, and missing-information tasks. These configuration-level scores do not test cold-expert mitigation, cross-expert transfer, or longitudinal distillation.
