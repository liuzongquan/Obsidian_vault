---
title: "Bradley-Terry Training Can Distort Outcome Probabilities of Initially Accurate Language World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25594"
tags: ["Bradley-Terry", "世界模型", "概率失真"]
---

# Bradley-Terry Training Can Distort Outcome Probabilities of Initially Accurate Language World Models

证明Bradley-Terry训练会扭曲准确语言世界模型的结果概率，并分析其代价。

[阅读原文](https://arxiv.org/abs/2611.25594)

## 内容

arXiv:2611.25594v2 Announce Type: replace-cross
Abstract: Comparative feedback, in which a judge says which of two candidate outcomes is closer to what happened, is a practical way to train language world models that assign probabilities to an action's outcomes. We show that, fitted with a Bradley-Terry objective, it need not teach the true outcome probabilities and can distort accurate ones. On a simulated robot push with enumerated outcome distributions, this objective takes a model that is accurate on unseen layouts (hazard error 2.4 percentage points, pp) and moves 33 to 43 pp of its probability onto outcomes that none of a condition's enumerated branches produces. The cause is the objective, not the comparisons: its optimum, computed before training, predicts where the model ends up, and a likelihood that knows the judge's rule learns from the same comparisons without the shift. The shift is robust: it recurs on unseen conditions, under five candidate laws and a three-fold denser enumeration, and about 29 pp remain without the physically impossible events. Its cost is conditional: with those events it inflates hazard probabilities, and a threshold inherited from the pre-feedback model costs about 3 pp of utility per decision on trained and 1 to 2 pp on unseen conditions, through false rejects; without them the utility loss averages below 1 pp over six seeds, though a small regret in action choice remains. Audits of readout, response and decision trace the effect from probabilities to actions.
