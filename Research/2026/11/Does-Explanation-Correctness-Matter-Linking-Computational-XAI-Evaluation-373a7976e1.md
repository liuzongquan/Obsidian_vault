---
title: "Does Explanation Correctness Matter? Linking Computational XAI Evaluation to Human Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.25251"
tags: ["XAI", "解释正确性", "用户研究"]
---

# Does Explanation Correctness Matter? Linking Computational XAI Evaluation to Human Understanding

通过200人用户实验检验XAI解释正确性与人类理解的关系，发现并非所有正确性差异都影响理解。

[阅读原文](https://arxiv.org/abs/2603.25251)

## 内容

arXiv:2603.25251v3 Announce Type: replace-cross
Abstract: Explainable AI (XAI) methods are commonly evaluated using functional correctness metrics, also called faithfulness or fidelity, which estimate how closely an explanation reflects the model's reasoning. Higher correctness is assumed to produce better human understanding, but this link has not been tested with controlled levels. We conducted a user study (N=200) that manipulated explanation correctness at four levels (100%, 85%, 70%, 55%) in a synthetic time series classification task where participants could not rely on domain knowledge or visual intuition. Explanations were constructed to resemble feature attributions, with correctness defined against a known ground truth rather than estimated from a trained model. Participants predicted a simulated AI's decisions from these explanations (forward simulation), and we used their forward simulation accuracy as a proxy for understanding. Correctness affected forward simulation accuracy, but not at every level: accuracy dropped at 70% and 55% relative to 100%, with no further reduction below 70% and no conclusive difference between 85% and 100%. Lower correctness reduced how many participants predicted accurately rather than lowering accuracy uniformly, and even with fully correct explanations, only a subset of participants predicted well above chance. In exploratory analyses, some participants predicted decisions accurately but described the wrong pattern when asked what the AI used, and self-reported ratings correlated with forward simulation accuracy only when explanations were fully correct. These findings suggest that, for feature-attribution-style explanations, not all differences in functional correctness translate to differences in human understanding, highlighting the need to validate functional metrics against human outcomes.
