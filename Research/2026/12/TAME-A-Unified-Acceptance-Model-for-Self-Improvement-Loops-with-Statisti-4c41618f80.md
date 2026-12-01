---
title: "TAME: A Unified Acceptance Model for Self-Improvement Loops with Statistical Guarantees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40416"
tags: ["TAME", "自改进循环", "接受准则"]
---

# TAME: A Unified Acceptance Model for Self-Improvement Loops with Statistical Guarantees

提出统一自改进接受模型TAME，用容忍度、锚点与边际为部署状态提供统计保证。

[阅读原文](https://arxiv.org/abs/2611.40416)

## 内容

arXiv:2611.40416v1 Announce Type: cross
Abstract: Language-model systems can self-improve by rewriting their own answers, prompts or contexts from feedback, while a rule decides which rewrite is deployed. Existing loops differ in that rule, and few rules come with a guarantee about what they deploy. We present a unified model, TAME, that covers most of them: a {proposer} is any procedure, from one edit to a whole run of an optimizer, and an {acceptance rule} is the decision that replaces the deployed state. A rule is a setting of four components: a category-wise {T}olerance $\eta$, the {A}nchor that each category is compared with, a {M}argin on the average score, and the {E}valuation data. Each goal has its own guarantee, which holds for any proposer and for every state deployed during the loop. A margin above the estimation noise keeps the average from falling. The start anchor keeps every category within tolerance plus estimation error of its starting level, and the record anchor does the same for the best level reached; the commonly used incumbent anchor does neither, because losses accumulate. These guarantees require deciding on data the proposer has not seen, and their cost is fewer accepted updates. In simulation, with the conditions of the theorems enforced, no failure occurs and the loop still improves, at the cost of more evaluation data. With the smaller samples used in practice, in simulated loops and in an LLM prompt-editing loop on Reasoning Gym tasks, each missing component produces its expected failure. Without an anchor, a category was lost at some deployed state in 13 of 30 LLM runs while the average rose, never visibly at the final state; with the start or record anchor, in none of 30.
