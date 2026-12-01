---
title: "SE-JEPA: Self-Evolving Latent World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39434"
tags: ["SE-JEPA", "世界模型", "持续学习"]
---

# SE-JEPA: Self-Evolving Latent World Models

提出SE-JEPA将部署经验转化为可复用预测知识，在PushObj与PushT视觉变化上提升15+百分点。

[阅读原文](https://arxiv.org/abs/2611.39434)

## 内容

arXiv:2611.39434v1 Announce Type: new
Abstract: We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes. The method decouples fast within-episode adaptation from cross-episode learning, building predictive capabilities by replaying observed interaction trajectories rather than directly inheriting episode-specific weight updates. SE-JEPA automatically groups predictively compatible trajectories into predictive domains and trains a separate slow predictor for each domain in a fixed representation space. Prediction errors guide experience selection and predictor validation, while current interactions determine which predictor to use for planning. The framework requires neither predefined domain labels nor domain-switch signals and supports both gradient-based and sampling-based planners. Experiments show that SE-JEPA improves test success over AdaJEPA by 15.4-17.1 percentage points on unseen PushObj shapes during pretraining and 15.9-18.7 points on PushT visual shifts. In a repeated-goal stream spanning 14 shape and visual conditions, online success increases from 65.3% to 75.5% over five deployment rounds. Furthermore, with DINO-WM as the backbone, a predictor trained through a single consolidation pass reduces Chamfer distance by 47% on rope instances excluded from learning, without within-episode adaptation. These results demonstrate that SE-JEPA not only corrects current predictions but also enables world models to continually improve subsequent planning. Project Website: https://celveen.github.io/SE-JEPA-Page.
