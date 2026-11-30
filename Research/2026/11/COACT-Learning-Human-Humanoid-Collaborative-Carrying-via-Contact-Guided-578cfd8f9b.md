---
title: "COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35808"
tags: ["人形机器人", "协同搬运", "接触引导"]
---

# COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking

提出COACT接触引导框架，学习人形机器人抬升-搬运-放置协作，真机成功率76.67%。

[阅读原文](https://arxiv.org/abs/2611.35808)

## 内容

arXiv:2611.35808v1 Announce Type: cross
Abstract: Human--humanoid collaborative carrying requires establishing contact for lifting, maintaining it during carrying, and releasing it after placing. Existing approaches either rely on model-based pipelines with hand-crafted subtasks and per-subtask contact constraints, or learn only lifting or carrying with pre-established robot--object contact. To enable lifting--carrying--placing behavior from an initially unheld object without hand-crafted subtasks, we propose COACT, a contact-guided motion tracking framework that learns a single policy from human--object--human demonstrations, with demonstrated contact as explicit guidance for both retargeting and policy learning. We first introduce COACT-Retarget, a contact-guided dynamic retargeting method that converts imperfect human demonstrations into dynamically feasible references with stable hand--object contact and minimal penetration. Building on these high-quality trajectories, we further propose COACT-Policy, a closed-loop collaborative policy learning procedure that couples COACT-Partner, a physical co-actuating partner, with a single humanoid policy through shared object dynamics. Contact labels guide partner assistance and humanoid contact behavior, enabling the policy to learn contact transitions, whole-body coordination, load sharing, and adaptation across multiple objects and motions. In simulation, the policy completes the full lifting--carrying--placing sequence on 83.86% of the training references and achieves 46.78% under large initial object-pose perturbations, outperforming policies trained on other retargeting references in both settings. On real hardware, the same policy achieves 76.67% success over 120 trials across 7 objects and 12 lifting--carrying--placing sequences.
