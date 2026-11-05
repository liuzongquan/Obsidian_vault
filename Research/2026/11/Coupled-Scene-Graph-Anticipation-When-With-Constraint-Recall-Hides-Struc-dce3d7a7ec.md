---
title: "Coupled Scene Graph Anticipation: When With-Constraint Recall Hides Structural Inconsistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06738"
tags: ["CoupledSGA", "场景图预测", "结构一致性"]
---

# Coupled Scene Graph Anticipation: When With-Constraint Recall Hides Structural Inconsistency

提出CoupledSGA用关系交互图与结构一致性损失约束场景图预测，并指出With-Constraint评估无法反映组内冲突。

[阅读原文](https://arxiv.org/abs/2611.06738)

## 内容

arXiv:2611.06738v1 Announce Type: new
Abstract: Scene Graph Anticipation (SGA) predicts object relationships in future video frames. Continuous-time SGA models evolve each subject-object pair with an independent Neural ODE, so relationships sharing an entity cannot influence one another during integration, and nothing prevents mutually exclusive predictions, such as "sitting on" and "standing on", for the same pair. We introduce CoupledSGA, which links such relationships through a Relationship Interaction Graph with graph attention inside the ODE vector field, and adds a Structural Consistency Loss ($\mathcal{L}\_{SC}$) based on a matrix of mutually exclusive predicates.
Developing CoupledSGA revealed a limitation of the evaluation protocol. With-Constraint evaluation keeps one predicate per group for each subject-object pair, so its R@K and mR@K cannot capture the within-group violations targeted by $\mathcal{L}\_{SC}$: we prove they are unchanged whenever each group's winning predicate and its score are held fixed. We further show that the gradient of $\mathcal{L}\_{SC}$ depends on predicate scores rather than ground-truth labels: for two-predicate rules it amplifies the ordering the model already holds, and when all scores in a group are equal it suppresses predicates in more exclusion rules more strongly, explaining why the penalty can lower recall while improving consistency.
On Action Genome, activating $\mathcal{L}\_{SC}$ after two warm-up epochs reduces R@20 from 42.21% to 35.18% while lowering the No-Constraint contradiction rate from 45.92% to 4.07% (matched-budget R@20: 40.48% CoupledSGA vs. 44.78% SceneSayerODE). CoupledSGA is a testbed, not a state-of-the-art claim: With-Constraint recall captures the cost of enforcing structural consistency but not the improvement. We recommend reporting No-Constraint results alongside a contradiction rate for methods that constrain predicate co-activation.
