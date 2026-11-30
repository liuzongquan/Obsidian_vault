---
title: "FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35455"
tags: ["FINDER", "测试时学习", "深度研究Agent"]
---

# FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents

论文分析测试时学习对深度研究Agent的改变并提出FINDER，按找、验、决三阶段组织经验，四个主干模型准确率提升3.7-19.2点。

[阅读原文](https://arxiv.org/abs/2611.35455)

## 内容

arXiv:2611.35455v1 Announce Type: new
Abstract: Test-time learning (TTL) lets a frozen language-model agent keep improving after deployment by turning its own experience into natural-language lessons read from its context. Its accuracy gains, however, do not reveal what the learned experience changes; this question remains under-explored for deep research, where an agent must repeatedly search, verify evidence, and decide when to answer. We present a process-level study on BrowseComp-Plus: we assign every incorrect trajectory from three frozen backbones a primary failure family and use the same families to classify the behavioral targets of experience learned by two representative TTL methods. Failures are concentrated but model-specific. General-purpose TTL raises accuracy without reliably repairing the dominant families, even though the learned artifacts already cover those families. This coverage-outcome mismatch shows that naming a failure in experience is not sufficient to change the action that produces it. Guided by this finding, we propose FINDER, which organizes experience by the Find, Verify, and Decide stages of the search workflow, diagnoses where a failed rollout diverges from a successful one, grounds a corrective lesson in that contrast and in retriever feedback, and curates it into a bounded playbook. Across four frozen backbones, FINDER improves judged accuracy by 3.7 to 19.2 points, and the same diagnostic shows that its gains repair each backbone's own bottlenecks with far fewer regressions than the baselines and without issuing more searches. Our code is available at https://github.com/larryinx/finder.
