---
title: "A context-adaptive policy framework for robust and reactive robotic manipulation via uncertainty-aware imitation learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.24035"
tags: ["机器人操作", "模仿学习", "不确定性感知"]
---

# A context-adaptive policy framework for robust and reactive robotic manipulation via uncertainty-aware imitation learning

提出上下文自适应策略框架，结合任务参数化模仿学习与不确定性感知专家混合，提升机器人操作鲁棒性。

[阅读原文](https://arxiv.org/abs/2410.24035)

## 内容

arXiv:2410.24035v3 Announce Type: replace-cross
Abstract: Generating robust and reactive manipulation strategies that can adapt to changing context information is a challenging task in robotics. Over the years, Learning from Demonstration (LfD) has emerged as an intuitive and effective solution for generating reactive policies, particularly by following dynamical-system(DS)-based approaches. However, most state-of-the-art DS-based approaches focus on addressing the robustness limitations, overlooking the modulation of policies in response to the environment. As a result, they tend to be inflexible with respect to parameterization by task-dependent variables. In this work, we build on existing work on policy fusion and uncertainty quantification to propose a context-adaptive policy framework that combines task-parameterized, robust and reactive manipulation. For this, we use LfD to acquire a policy that is conditioned on the robot state and low-dimensional task-dependent parameters reflecting the environment. We combine the learned policy with additional uncertainty-aware policies using a Mixture of Experts (MoE) formulation to improve its out-of-distribution (OOD) robustness and convergence behavior. The approach is evaluated on the LASA handwriting dataset and on a real 7-DoF robot in three scenarios: force-conditioned grasping, manipulation of deformable food items and object-centric grasping.
