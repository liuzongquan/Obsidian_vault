---
title: "Certifying That an Agent Skill Helps: Anytime-Valid, Resubmission-Proof and Verifiable Admission for Skill Registries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40028"
tags: ["技能注册表", "任意时点有效", "错误发现控制"]
---

# Certifying That an Agent Skill Helps: Anytime-Valid, Resubmission-Proof and Verifiable Admission for Skill Registries

提出技能注册表准入检验框架，支持顺序检验、重复提交与可复算凭证。

[阅读原文](https://arxiv.org/abs/2611.40028)

## 内容

arXiv:2611.40028v1 Announce Type: new
Abstract: Skill registries for LLM agents decide which skills to list by running an agent with and without each skill. These decisions are sequential, span many skills, and face resubmission. We assemble a gate that stays valid under all three: a paired exam on commit-reveal hidden variants, a betting test with a futility margin, online e-value false-discovery control with alpha-spending over a skill's resubmissions, and a credential from which anyone can recompute the decision. For gates whose exams are fixed in advance, we show that resubmission protection costs an honest author, up to additive constants, at least the entropy of their attempt count in units of the information per variant; spending the error budget according to the attempt-count law attains this, and a level-tuned mixture of bets attains it to first order without knowing the effect. In simulation, in a registry past its first 50 exams that also controls its false-discovery rate online, that control sets the level in over 99% of exams, so resubmission protection is nearly free. Per-skill evidence is still too thin for sequential certification: on two public benchmarks, no betting test admits a skill from 10 paired units, and online control admits 2.4 of 87 SkillsBench skills from 18. In committed live studies on generated task families with Claude Haiku 5.5 and Nemotron 3.5 Super VL, the gate admitted every skill whose lift could be certified within the committed budget, including both skills we wrote to help and all three published skills it tested, and refused a planted answer leak, skills with wrong instructions and every placebo that did not itself raise the pass rate. On a task family built by Google DeepMind no published math skill helped, and the gate refused them all; with Nemotron a skill we wrote to hurt helped slightly and reached the variant cap unadmitted. Anyone can recompute every decision from the released ledger.
