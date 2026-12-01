---
title: "What Can Activation Patching Actually Establish? Reachable-State Geometry and the Limits of Mechanistic Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39166"
tags: ["激活修补", "机制可解释性", "四点传输对比"]
---

# What Can Activation Patching Actually Establish? Reachable-State Geometry and the Limits of Mechanistic Evidence

提出分析激活修补可识别机制的理论框架与四点传输对比，在GPT-2和Qwen模型上检验单点修补遗漏的交互效应。

[阅读原文](https://arxiv.org/abs/2611.39166)

## 内容

arXiv:2611.39166v1 Announce Type: cross
Abstract: Activation patching is a central tool of mechanistic interpretability, and circuit explanations are often built from single-site measurements. Suppose patching a head moves a logit difference by +0.5. Does the head still contribute +0.5 after an upstream head changes? Explanations that reuse such effects assume it does, yet patching one site at a time generally cannot test this assumption. We give a framework that determines, from the internal states an experiment reaches and before any output is read, which candidate mechanisms it can distinguish. For idealised connections, we prove which polynomial interactions single-site patching can miss on affine, normalisation, softmax and gated connections; on affine connections it misses 30.0% of the dimensions of the cubic hypothesis class with two sites and 71.4% with five. In 185 screened runs in GPT-2 small, Qwen3-8B and Qwen3.5-9B, the interaction predicted by the connection was over ten times more visible, in mean square, under joint patching (both sites at once) than under single-site patching in 171/185 runs, and this advantage beat that of 95% of random directions in 180/185. We then propose a direct test, the four-point transport contrast, which executes the two interventions single-site patching omits. On the indirect-object-identification circuit in GPT-2 small, with the downstream Name Mover head's output fixed, changing the upstream S-Inhibition head changed the Name Mover's effect by only 2.62% of its typical size in the median run (root mean square over tested states), and a preregistered replication on 24 new prompts met both size criteria in all 8 templates. We also identify two pitfalls in comparing patching designs and provide a reporting checklist. Together, these results show researchers, before any readout is scored, what a patching experiment can establish, and test directly whether a head's measured effect carries over.
