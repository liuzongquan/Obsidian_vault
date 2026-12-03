---
title: "EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03867"
tags: ["EGAL", "多智能体", "研究构思"]
---

# EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation

论文提出推理期多智能体对抗学习框架EGAL，将优化步骤锚定检索证据，在千篇论文与九个开源模型上提升可行性22-31%。

[阅读原文](https://arxiv.org/abs/2612.03867)

## 内容

arXiv:2612.03867v1 Announce Type: new
Abstract: Large language models have shown promise in automating research ideation, yet their quality is fundamentally constrained by the frozen parametric knowledge encoded during pre-training. We introduce EGAL (Evidence-Grounded Adversarial Learning), an inference-time multi-agent framework that addresses this limitation by grounding every adversarial optimisation step in dynamically retrieved external evidence. An Optimizer agent converts identified weaknesses into targeted literature queries within the same inference call, injecting retrieved contrasting papers into each subsequent revision step. A Dual-Criterion Discriminator enforces convergence only when the revised idea both improves over the previous iteration and demonstrably addresses the retrieved evidence, preventing surface-quality plateaus from masking unresolved evidence gaps. Across 1,000 papers spanning five scientific domains and nine open-weight language models (7B-685B parameters), EGAL improves feasibility by 22-31% over a parametric adversarial baseline. Over the same baseline, the Evidence Engagement Rate rises from 21% to 68% and the share of ideas free of direct contradiction by the retrieved evidence from 71% to 91%, indicating that the refined ideas explicitly engage the retrieved literature rather than only improving surface fluency.
