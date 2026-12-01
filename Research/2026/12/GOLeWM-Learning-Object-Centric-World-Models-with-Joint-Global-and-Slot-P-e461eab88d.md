---
title: "GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41536"
tags: ["GOLeWM", "对象中心", "世界模型"]
---

# GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction

提出GOLeWM，联合全局与对象级预测学习对象中心世界模型，四环境平均成功率92.9%。

[阅读原文](https://arxiv.org/abs/2611.41536)

## 内容

arXiv:2611.41536v1 Announce Type: new
Abstract: Joint-Embedding predictive architectures (JEPAs) provide an efficient framework for learning world models by predicting how latent representations change in response to actions. In many such models, the learned representation summarizes the scene, leaving individual entities and interactions implicit. Object-centric encoders make individual objects explicit, but often rely on image or feature reconstruction during training. In this work, we introduce GOLeWM (Global and Object-centric LeWorldModel), a framework that jointly learns object-centric representations and their action-conditioned dynamics from pixels without reconstruction or pretraining. GOLeWM trains a shared object-centric encoder with two predictive branches. The global branch aggregates object representations into a scene embedding and predicts how it changes, with SIGReg discouraging collapse. The object-level branch predicts how entities evolve, allowing planning directly in object space. We benchmark GOLeWM on four visual-control environments, achieving a mean success rate of 92.9%, exceeding the averages for LeWorldModel (79.8%), Sub-JEPA (86.1%), and DINO-WM (84.8%).
