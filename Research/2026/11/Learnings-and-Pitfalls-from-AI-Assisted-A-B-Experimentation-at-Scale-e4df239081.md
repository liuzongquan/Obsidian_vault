---
title: "Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04515"
tags: ["A/B实验", "LLM智能体", "统计有效性"]
---

# Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale

总结大规模AI辅助A/B实验智能体的经验：模型负责选择与排序流程，确定性代码计算所有数值。

[阅读原文](https://arxiv.org/abs/2611.04515)

## 内容

arXiv:2611.04515v2 Announce Type: replace
Abstract: A/B testing underpins product decisions by providing trustworthy, reproducible quantification of proposed changes' effects. Growing large language model (LLM) capabilities have motivated efforts to automate experimentation workflows. Yet LLMs are nondeterministic and prone to hallucination, properties that conflict with the trust experimentation systems must provide. Experiments are also operationally messy: diagnosing anomalies, debugging configurations, and conducting bespoke follow-up analyses require flexible reasoning and manual effort. These tasks let agents accelerate experimentation without replacing its deterministic statistical foundations.
We report lessons from building and operating such an agent. Our central finding is that this tension is resolved not by making the model deterministic, but by bounding where its nondeterminism can reach; the model selects and sequences procedures, while deterministic code computes every quantity it reports. Three consequences surprised us: withholding information from the model improved its answers, demand concentrated on mundane retrieval rather than the autonomous decisions we anticipated, and the agent's eagerness to help threatened statistical validity.
