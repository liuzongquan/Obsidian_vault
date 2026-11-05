---
title: "Human Motion Prediction via Continual Prior Compensation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06637"
tags: ["人体运动预测", "持续学习", "先验补偿"]
---

# Human Motion Prediction via Continual Prior Compensation

提出持续先验补偿框架CPC，分阶段训练人体运动预测并补偿先验信息遗忘。

[阅读原文](https://arxiv.org/abs/2611.06637)

## 内容

arXiv:2611.06637v1 Announce Type: cross
Abstract: Human Motion Prediction (HMP) aims to predict future human poses at different moments according to observed past motion sequences. Previous approaches mainly treated the prediction of different temporal moments as a single prediction task and learned the predictions of varied moments simultaneously, which would encounter a main limitation: the learning of short-term predictions (referring to ``near-future'' prediction) could be hindered by the predictions of long-term (referring to ``far-future'' prediction) motions. In this paper, we develop a novel temporal continual learning framework called Continual Prior Compensation (CPC) to progressively train HMP models, in which we divide the prediction task of motions corresponding to varied temporal moments into several subtasks and train the model in a multi-stage manner. To mitigate the prior information forgetting in the progressive training, we further introduce a learnable random variable Prior Compensation Factor (PCF) to explicitly measure the prior knowledge loss. We theoretically show that the PCF can be efficiently learned together with the model parameters by minimizing a reasonable upper bound of the objective function. The proposed CPC is further enhanced to estimate the prior information loss for each subtask and a new framework called Continual Prior Compensation++ (CPC++) with Fine-Grained Prior Compensation Factor (FGPCF) is finally developed. Our CPC and CPC++ frameworks are quite flexible and can be easily integrated with different HMP backbone models and adapted to various datasets and applications. Extensive experiments on three HMP benchmark datasets using multiple SOTA HMP backbones (PGBIG, siMLPe, MotionMixer, and LTD) demonstrate the effectiveness and flexibility of our frameworks.
