---
title: "Guilt by Association: Semantic Leakage Drives Associative Gender Bias"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28944"
tags: ["语义泄漏", "性别偏见", "联想偏差"]
---

# Guilt by Association: Semantic Leakage Drives Associative Gender Bias

研究语义泄漏驱动的联想性别偏见，发现概念即使不归属于实体也会影响生成。

[阅读原文](https://arxiv.org/abs/2610.28944)

## 内容

arXiv:2610.28944v1 Announce Type: new
Abstract: Semantic leakage occurs when a concept in the prompt steers model generation about an entity, even though the concept is irrelevant to it (e.g., a person who likes yellow is said to work as a school bus driver). It has mostly been studied in settings where the concept is directly attributed to the entity the model is asked about. This leaves open whether leakage is a flawed heuristic, where the model builds a profile of that entity, or a much broader associative tendency, e.g., working across seemingly unrelated entities. We argue for the latter: even after removing the attribution of the concept to the specific entity, leakage persists. Next, we extend this idea to gender bias. While work on gender bias in LMs typically looks at cases where the stereotyped concept is attributed to an entity, our findings suggest that a concept may steer outputs with its mere presence in the scene. We show this using gendered concepts under two conditions: when the subject engages with the concept, and when the concept just sits in the scene. We find that both shift model generation toward the stereotype to a similar extent. Together, our results suggest that semantic leakage drives a form of bias that is overlooked by current evaluations.
