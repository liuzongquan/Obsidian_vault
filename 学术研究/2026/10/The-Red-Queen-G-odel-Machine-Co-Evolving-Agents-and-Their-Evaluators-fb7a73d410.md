---
title: "The Red Queen G\\\"odel Machine: Co-Evolving Agents and Their Evaluators"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.26294"
tags: ["红皇后哥德尔机", "自进化智能体", "评测器共进化"]
---

# The Red Queen G\"odel Machine: Co-Evolving Agents and Their Evaluators

提出红皇后哥德尔机让智能体与评测器共同进化，DeepSWE通过率由75.0%升至82.1%并抑制自偏好偏差。

[阅读原文](https://arxiv.org/abs/2606.26294)

## 内容

arXiv:2606.26294v3 Announce Type: replace-cross
Abstract: Self-improving agents are state-of-the-art on agentic coding benchmarks, yet their search methods assume a stationary evaluation criterion. This ignores a central feature of evolution: species adapt as their environments change with them. We introduce the Red Queen G\"odel Machine (RQGM), an evolutionary framework for recursive self-improvement under non-stationary utilities. This allows learned evaluators to improve alongside the agents they guide. On DeepSWE, the RQGM improves over its fixed-evaluator baseline by adding a complementary agent-as-a-judge code-review signal: a co-evolved reviewer grades coder patches to guide search. At low reasoning effort, the RQGM coder passes 82.1% of held-out tasks against the baseline's 75.0%, and nearly matches the GPT-6 Astra model at high effort. In scientific paper writing and reviewing, and Olympiad-level proof writing and grading, co-evolved evaluators provide an evaluation criterion. Anchored to human IMO grades, a co-evolved grader writes its own milestone rubric and exceeds static baselines at a 3x lower search cost, driving the prover to the best mean score. Since the RQGM can modify the search objective across epochs, it can regularize the search. For example, the RQGM reduces self-preference bias via an additional adversarial objective to discover reviewers equally stringent on AI and human work. Guided by these calibrated reviewers, co-evolved writers reach 1.78x-1.86x higher acceptance rates than the baseline under an agent-as-a-judge panel. The RQGM enables self-improving systems where agents and evaluators recursively bootstrap each other beyond static evaluation.
