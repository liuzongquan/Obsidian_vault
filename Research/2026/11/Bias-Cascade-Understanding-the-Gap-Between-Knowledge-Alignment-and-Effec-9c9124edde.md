---
title: "Bias Cascade: Understanding the Gap Between Knowledge Alignment and Effect Replication in LLM-based Social Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28854"
tags: ["REFLEX", "社会模拟", "偏差级联"]
---

# Bias Cascade: Understanding the Gap Between Knowledge Alignment and Effect Replication in LLM-based Social Simulation

构建REFLEX基准含30个经典社会实验，发现LLM知识判断方向得分0.847而效应模拟仅0.453，因果链越长复现越差。

[阅读原文](https://arxiv.org/abs/2611.28854)

## 内容

arXiv:2611.28854v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are increasingly used to simulate participants in social experiments. Existing research has primarily focused on aligning social knowledge and isolated responses, while overlooking whether simulations can reproduce the collective effects of social interventions. This distinction is critical due to a failure mechanism we call a $bias$ $cascade$: similar individual states can lead to different actions, while agreement on isolated actions can still produce divergent outcomes through dynamic interactions. As a result, models may produce accurate social judgments yet fail to reproduce the outcomes of classic human studies. To investigate this problem empirically, we introduce $REFLEX$ (Reproducing Effects of Foundational Literature EXperiments), a benchmark of 30 counterfactual social experiments grounded in classic human studies that compares knowledge judgment with effect simulation. Knowledge judgment directly predicts the direction of an intervention's effect, whereas effect simulation fixes the scenario and participants while varying one prespecified social factor, with agents generating actions from local observations that are aggregated into macro-level average treatment effects. Compared with human-study findings, the best-performing model achieves net directional scores of 0.847 for knowledge judgment and 0.453 for effect simulation. Moreover, longer causal chains are associated with poorer effect replication, consistent with the bias-cascade hypothesis. These findings reveal a substantial gap between knowledge alignment and effect replication, showing that current LLMs remain inadequate for reliably simulating collective human behavior.
