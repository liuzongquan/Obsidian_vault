---
title: "CaFe: Causally Faithful Conditional Traffic Scenario Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22855"
tags: ["CaFe", "交通场景生成", "意图泄漏"]
---

# CaFe: Causally Faithful Conditional Traffic Scenario Generation

论文提出CaFe因果忠实条件交通场景生成，构建53.1万场景数据集，消除私有意向泄漏并保持WOSAC真实感0.763。

[阅读原文](https://arxiv.org/abs/2611.22855)

## 内容

arXiv:2611.22855v1 Announce Type: cross
Abstract: Language-conditioned traffic simulation enables scalable test scenarios steered by natural language. The goal is to control selected agents while surrounding traffic reacts to their observed behaviour. For example, a vehicle instructed to cut in late should cause the following vehicle to brake only when the manoeuvre becomes observable. Yet simulators can leak private instructions across agents, causing surrounding vehicles to react before the instructed behaviour becomes observable. Such premature reactions defuse desired events and alter the ensuing closed-loop scenario. Existing benchmarks measure what agents do, not what they could have known, leaving this failure unmeasured. We formalise it as intent leakage and address it through evaluation, data and modelling. Our paired intervention test holds an instructed agent's executed trajectory fixed while varying its private instruction, isolating leakage-induced changes in surrounding agents. We also construct WOMD-PACT, an automatically generated, verifiable dataset of 531,099 WOMD scenes with timed behaviour tags with reaction episodes identified through a counterfactual ghost test and grounded private instructions. Finally, we introduce CaFe, a dual-stream diffusion-forcing simulator fine-tuned in closed loop that restricts inter-agent interactions to public beliefs, preserving legitimate anticipation without leaking private intent. Our evaluation reveals that existing conditioning designs displace 23-83% of nearby uninstructed agents through private-intent leakage, even when the instructed agent's executed motion is held fixed. CaFe eliminates measurable leakage while maintaining comparable WOSAC realism (0.763), demonstrating that causal faithfulness can be enforced without sacrificing measured simulation realism.
