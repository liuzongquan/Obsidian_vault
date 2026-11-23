---
title: "CENTRY: A Probabilistic Latent-State Model for Continual AI Risk Estimation, Monitoring, and Regulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26940"
tags: ["CENTRY", "AI风险监测", "潜变量模型"]
---

# CENTRY: A Probabilistic Latent-State Model for Continual AI Risk Estimation, Monitoring, and Regulation

提出持续估计与监测AI风险的概率框架，将风险分解为数据、硬件、模型三类慢潜状态并给出形式化保证。

[阅读原文](https://arxiv.org/abs/2611.26940)

## 内容

arXiv:2611.26940v1 Announce Type: cross
Abstract: Artificial Intelligence (AI) systems are increasingly deployed in safety-critical applications, yet existing AI safety frameworks primarily define, categorize, or govern AI risk rather than proposing implementable models and methods for continually estimating, monitoring, and regulating risk throughout an AI system's operational lifetime. This paper proposes CENTRY, a probabilistic framework that enables continual risk estimation, monitoring, and regulation of a deployed AI system from its interactions with its environment. The framework models AI risk as arising from three intrinsic sources: datasets, hardware resources, and models/algorithms. A structured latent-variable model is developed in which the latent representation is decomposed into a fast interaction subspace that captures the evolving AI--environment dynamics and three slow latent subspaces that encode the long-term risk states associated with the dataset, hardware, and model components. Rather than requiring a ground-truth risk label at every time step, the component-risk states are treated as latent variables and are learned by maximizing a variational evidence lower bound, optionally informed during training and continual refinement by evidence-supported behavior--cause records. The resulting framework unifies continual probabilistic inference, online risk estimation, and adaptive risk regulation in an implementable architecture. Under the explicit assumptions stated for the corresponding results, we establish formal guarantees spanning safety, learning, inference, and operations, including finite-horizon and asymptotic risk-budget compliance, regret and convergence bounds for adaptive regulation, consistency and identifiability of component-risk ratings, and detection-delay, false-alarm, containment, and computational-complexity characterizations.
