---
title: "MolmoMotion: Forecasting Point Trajectories in 3D with Language Instruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.18558"
tags: ["MolmoMotion", "3D点轨迹预测", "PointMotionBench"]
---

# MolmoMotion: Forecasting Point Trajectories in 3D with Language Instruction

提出目标条件3D点运动预测任务，构建116万视频轨迹语料MolmoMotion-1M与人类核验基准，模型显著优于已有基线。

[阅读原文](https://arxiv.org/abs/2606.18558)

## 内容

arXiv:2606.18558v2 Announce Type: replace
Abstract: Motion forecasting is central to visual intelligence: agents must anticipate how objects will move in order to plan actions, reason about physical interactions, and synthesize realistic futures. We argue that 3D points in world coordinates provide a general representation that is class-agnostic, view-stable, compact, and directly useful for downstream tasks. We formalize the task of goal-conditioned 3D point motion forecasting: given a short visual history, a set of 3D query points on an object of interest, and a language description of the intended goal, the model predicts the future 3D trajectory of each point. We introduce a full stack to study this task at scale: (1) MolmoMotion-1M is a large corpus of action-described, object-grounded 3D point trajectories annotated from 1.16M unconstrained videos; (2) PointMotionBench is a human-verified benchmark spanning 111 object categories and 61 motion types; and (3) MolmoMotion is a general motion forecasting model that supports both autoregressive coordinate prediction and flow-matching-based trajectory generation. MolmoMotion accurately predicts diverse motion patterns with different language instructions, and significantly outperforms existing motion prediction baselines on PointMotionBench. Finally, we show that the learned 3D motion prior transfers well to downstream applications: it improves training efficiency and generalization for robot manipulation, and its predicted trajectories provide effective motion guidance for generative models to synthesize videos with more realistic object motion.
