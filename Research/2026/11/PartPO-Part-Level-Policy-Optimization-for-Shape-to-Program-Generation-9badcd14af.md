---
title: "PartPO: Part-Level Policy Optimization for Shape-to-Program Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29213"
tags: ["PartPO", "形状程序生成", "强化学习"]
---

# PartPO: Part-Level Policy Optimization for Shape-to-Program Generation

提出PartPO按语义部件切分程序并施加部件级奖励，应用于MeshCoder后在ShapeNetCore与ABO上超过轨迹级RL。

[阅读原文](https://arxiv.org/abs/2611.29213)

## 内容

arXiv:2611.29213v1 Announce Type: new
Abstract: We present PartPO, a reinforcement learning method for generating structured shape programs from 3D point clouds. Existing shape-to-program models are trained with supervised learning on procedurally generated data and generalize poorly to more diverse shapes, while reinforcement learning from execution feedback assigns a single scalar reward to a long program that builds many parts, making credit assignment difficult. PartPO instead builds on a core property of the task: shape programs are self-describing, with each semantically named part produced by its own code block. It segments each generated program by its parts and applies part-level rewards only to the code of the corresponding part, a category reward only to the object name, and a shape-level reward to the whole program. The required part supervision is obtained without manual annotation, by grounding part names on target meshes with an open-vocabulary segmentation model prompt-tuned on the model's own outputs. Applied to MeshCoder, PartPO improves reconstruction accuracy and execution success on ShapeNetCore and ABO over the base model, rejection-sampling fine-tuning and trajectory-level RL, and generalizes to the unseen HSSD dataset. Code will be released at https://github.com/HannuoZ/PartPO.
