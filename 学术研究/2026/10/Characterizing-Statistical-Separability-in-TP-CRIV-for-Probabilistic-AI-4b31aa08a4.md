---
title: "Characterizing Statistical Separability in TP-CRIV for Probabilistic AI Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11163"
tags: ["TP-CRIV", "模型身份验证", "统计可分性"]
---

# Characterizing Statistical Separability in TP-CRIV for Probabilistic AI Models

刻画概率AI模型第三方身份验证的统计可分性，给出达到目标AUC所需挑战数与验证预算估计。

[阅读原文](https://arxiv.org/abs/2610.11163)

## 内容

arXiv:2610.11163v1 Announce Type: cross
Abstract: Third-party challenge-response identity verification (TP-CRIV) enables an independent verifier to assess whether a claimant possesses a model identical to a remotely deployed model without directly accessing the reference model. However, for probabilistic AI models, repeated executions of the same query may produce different outputs and therefore different verification observations. This raises the question of how such stochastic evidence should be accumulated and how much evidence is required for reliable verification.
In this work, we characterize statistical separability in TP-CRIV of probabilistic AI models. Specifically, we relate challenge-wise behavior of matching and non-matching provers to verification-level separability. The characterization explicitly describes how the numbers of independent challenges and repeated responses affect detection performance and enables the verification budget required for a target AUC to be estimated. We instantiate the proposed characterization for LLMs using open-ended challenges. The experiments demonstrate matching-non-matching separation, close agreement between theoretical and empirical AUCs, and consistent estimates of the minimum verification budgets. These results provide a statistical basis for relating probabilistic model behavior to verification-level separability and the evidence required for third-party verification.
