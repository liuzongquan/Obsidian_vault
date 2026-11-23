---
title: "PsyAgent: Constructing Human-like Agents Based on Psychological Modeling and Contextual Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.06158"
tags: ["PsyAgent", "人格建模", "多场景语境"]
---

# PsyAgent: Constructing Human-like Agents Based on Psychological Modeling and Contextual Interaction

提出PsyAgent，将大五人格先验与角色关系规范结合，生成稳定且情境敏感的人格化智能体。

[阅读原文](https://arxiv.org/abs/2601.06158)

## 内容

arXiv:2601.06158v3 Announce Type: replace
Abstract: Human-like agents must express stable dispositions while adapting to roles, relationships, and norms. We present PsyAgent, a schema-first framework that operationalizes the trait-context interface by coupling a Big Five trait prior with explicit social-structural conditioning. PsyAgent comprises (i) Individual Structure (IS), a machine-usable trait-grounded profile, and (ii) Multi-Scenario Contexting (MSC), a curated library of role-relationship-norm frames spanning eight everyday arenas. At inference, fixed structured prompts couple the active MSC frame with the IS profile, encouraging behavior that is stable yet context-sensitive. To demonstrate learnability beyond prompt engineering, we use IS x MSC to synthesize supervision and fine-tune compact backbones with PEFT (SFT and optional DPO). Under a controlled psychometric-style evaluation protocol in percentile space, PsyAgent improves trait-faithfulness and multi-turn persona consistency, and is competitive with several larger general-purpose instruction-tuned baselines under matched decoding and scoring controls. We further triangulate the automatic protocol with external benchmarks and a small blinded human study. Overall, PsyAgent provides a precise and data-efficient approach to personality-grounded, norm-aware agents.
