---
title: "AffectWorld: Benchmarking Emotion-Driven Future World Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18305"
tags: ["AffectWorld", "世界模型", "情绪预测"]
---

# AffectWorld: Benchmarking Emotion-Driven Future World Prediction

发布AffectWorld基准，从情绪-行动-世界状态链条评测世界模型，八个SOTA模型均表现明显不足。

[阅读原文](https://arxiv.org/abs/2610.18305)

## 内容

arXiv:2610.18305v2 Announce Type: replace-cross
Abstract: The world encompasses both physical environments and human actors. Predicting its evolution requires understanding both physical laws and how emotions shape human actions. However, existing world model benchmarks primarily assess physical plausibility and perceptual quality, leaving emotion-driven world evolution largely untested. We introduce AffectWorld, a benchmark that evaluates the chain Emotion - Action - World State through three tasks: World-State Consistency, Emotion-Action Consistency, and Causal Consistency. It comprises 1,498 everyday video samples annotated with plausible emotions, action tendencies, and atomic world-state constraints. A counterfactual subset of 223 samples tests whether changing an agent's emotion under fixed scene and event conditions yields corresponding changes in actions and consequences. We define seven metrics across the three tasks and an additional counterfactual metric, combining automatic visual assessment with human-calibrated VLM/LLM judgments. Evaluations of eight SoTA world models (e.g., Cosmos 3) required world-state change scores of 0.064-0.240 and counterfactual emotion sensitivity scores of 0.027-0.070 on a [0, 1] scale. These results reveal substantial gaps in generating the consequences of emotion-driven actions and adapting future predictions to emotional interventions. AffectWorld provides a testbed for advancing world models that capture how emotions shape future physical and social states\footnote{https://anonymous.4open.science/r/AffectWorld-Benchmark-370C/}.
