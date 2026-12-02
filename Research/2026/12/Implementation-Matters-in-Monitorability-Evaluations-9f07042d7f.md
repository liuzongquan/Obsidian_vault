---
title: "Implementation Matters in Monitorability Evaluations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00347"
tags: ["可监控性评测", "实现细节", "误报"]
---

# Implementation Matters in Monitorability Evaluations

研究指出可监控性评测的实现细节会显著改变结论，不少评测存在假阳性误分类。

[阅读原文](https://arxiv.org/abs/2612.00347)

## 内容

arXiv:2612.00347v1 Announce Type: new
Abstract: Robustly monitoring AI systems' misbehavior is critical to preventing real-world harm. A monitor is an automatic mechanism which tries to detect when LLMs misbehave. To assess the ability of monitors to detect misbehavior, prior work has developed monitorability evaluations. These evaluations are used to inform deployment decisions (e.g., the Claude Opus 4.6 and GPT-5.5 system cards), but it is not completely understood whether they are trustworthy indicators of our ability to detect misbehavior in the wild.
Motivated by this question, we define monitorability and monitorability evaluations. Within our definition we identify a set of implementation-level details that vary across existing monitorability evaluations. We find that some individually-reasonable decisions can substantially change downstream conclusions (e.g., about which actors appear most monitorable) while others make surprisingly little difference. For example, we find that many monitorability evaluations suffer from false, false positives, a common misclassification which vastly alters relative monitorability scores. More broadly, our study suggests there are fundamental, unresolved challenges to measuring monitorability.
