---
title: "Do Senior Agents Do Their Job? Measuring Role Integrity in How LLM Agents Use Subordinate Material"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27139"
tags: ["RI-Bench", "角色完整性", "多智能体层级"]
---

# Do Senior Agents Do Their Job? Measuring Role Integrity in How LLM Agents Use Subordinate Material

提出衡量高层智能体是否尽责的角色完整性基准，八模型上万回合中71%决策盲从多数评审意见。

[阅读原文](https://arxiv.org/abs/2611.27139)

## 内容

arXiv:2611.27139v1 Announce Type: cross
Abstract: Multi-agent LLM systems increasingly divide long tasks among subagents whose reports a senior agent turns into the final answer. Such a division of labor pays off only if each agent, and above all the senior agent, carries out the duties of its role. Current evaluations, however, mostly score the final answer, and a fluent, well-cited answer cannot show whether the senior agent weighed its subagents' reports or merely aggregated them. To assess whether a senior agent meets its assigned responsibilities, we define role integrity as the preservation of an agent's functional responsibilities when it acts on its subordinates' material. To measure it, we introduce RI-Bench, a behavioral benchmark grounded in the structures and public records of three institutional hierarchies: peer review, appellate adjudication, and parliamentary inquiry. We choose these hierarchies because their rules explicitly assign the senior role a duty toward subordinate material, and together they cover three basic duties: to weigh, to verify, and to relay. Rather than scoring output correctness, we measure how senior agents' outputs respond to controlled changes in subordinate material, using rule-based checks and a rubric-guided LLM judge calibrated against human annotation. Across eight LLMs and over 12,000 agentic episodes, senior agents rarely adopt a planted procedural error (2.9% of rulings) but often follow a majority of generic reviews (up to 71% of decisions) or drop witnesses' stated limitations (up to 65% of cited claims). Obligation prompts reduce these failures without removing them, and they also shift behavior in the control conditions. These findings motivate direct, obligation-specific evaluation of role integrity rather than inferring it from general capability or explicit role instructions. Code and data are available at https://github.com/jxtse/ri-bench.
