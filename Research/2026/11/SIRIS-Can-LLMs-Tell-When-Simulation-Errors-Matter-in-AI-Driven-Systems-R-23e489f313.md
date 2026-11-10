---
title: "SIRIS: Can LLMs Tell When Simulation Errors Matter in AI-Driven Systems Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10329"
tags: ["SIRIS", "仿真误差", "系统研究"]
---

# SIRIS: Can LLMs Tell When Simulation Errors Matter in AI-Driven Systems Research

SIRIS测试LLM能否判断仿真器误差是否会使系统设计推荐失效。

[阅读原文](https://arxiv.org/abs/2611.10329)

## 内容

arXiv:2611.10329v1 Announce Type: new
Abstract: LLM agents increasingly drive systems research and rely on simulators to evaluate candidate designs at scale. Simulators are imperfect by design: their modeling limitations can distort predictions yet leave the recommended design correct, or change which design should be selected. We introduce Siris to test whether LLMs can tell these cases apart, judging from their systems understanding when a limitation invalidates the simulator's recommendation. By perturbing a simulator, Siris constructs workload pairs with the same candidates, limitation, and simulator recommendation. The perturbation changes predictions on both workloads, yet a reference simulator supports the recommendation on only one. Evaluating thirteen frontier LLMs on LLM serving design problems, we find that identifying a limitation does not ensure a correct choice, and even the strongest models sometimes abandon valid recommendations. Self-correction through a review turn helps these models restore valid choices but introduces new errors in several others. These findings motivate evaluating systems understanding through design decisions under imperfect simulators.
