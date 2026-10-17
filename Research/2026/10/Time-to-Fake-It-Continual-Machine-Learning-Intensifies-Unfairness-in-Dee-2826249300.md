---
title: "Time to Fake It: Continual Machine Learning Intensifies Unfairness in Deepfake Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21974"
tags: ["深度伪造", "持续学习", "公平性"]
---

# Time to Fake It: Continual Machine Learning Intensifies Unfairness in Deepfake Detection

在11种深度伪造生成方法的时间序列上持续训练检测器，发现准确率下降通常加剧不公平且公平改善稀少。

[阅读原文](https://arxiv.org/abs/2610.21974)

## 内容

arXiv:2610.21974v1 Announce Type: cross
Abstract: Deepfake detectors safeguard against misinformation, rendering their failures as much a societal as a technical concern. As generators constantly evolve, detectors trained on static datasets miss newly arising threats, while progressive training interferes catastrophically. Yet, mitigating forgetfulness in terms of accuracy, the prevalent focus of continual learning (CL), is insufficient to reflect real-world impact. We therefore scrutinize the effects of CL methods with respect to evolving fairness. To this end, we analyze four dimensions of fairness across diverse demographics for detectors trained progressively on a chronological sequence of 11 real-world deepfake generation methods. Tracking fairness metrics over time, we expose non-trivial interplays between performance and fairness that depend on both the choice of CL algorithm and demographic intersections. We find accuracy degradation to typically exacerbate unfairness and, conversely, fairness improvements to remain scarce over time. Dissecting the CL method families (rehearsal, prompts, regularization), we observe that inequitable forgetting is not explained by underrepresentation alone, but likely entangled with representation learning. We thus issue a call to action for CL methods to take social outcomes into account when balancing the stability-plasticity tradeoff.
