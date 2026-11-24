---
title: "Two Actions from One State: Fork Futures Teach JEPA World Models to Compare"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28350"
tags: ["Fork-JEPA", "世界模型", "反事实动作"]
---

# Two Actions from One State: Fork Futures Teach JEPA World Models to Compare

提出Fork-JEPA用同一状态执行两个动作的叉 futures 识别反事实动作响应，提升视觉控制规划成功率。

[阅读原文](https://arxiv.org/abs/2611.28350)

## 内容

arXiv:2611.28350v1 Announce Type: cross
Abstract: JEPA world models are trained to predict logged transitions but used to compare counterfactual actions from one state. The logged behavior data show one action per state, and under a local linear approximation we prove the action response is unidentified along any direction the policy never varies within a state. We therefore supplement behavior data with measured outcomes of alternative actions from the same state. Our fork futures execute two actions from one restored state, and their outcome difference cancels the state term, identifying the action response on the sampled span. The resulting model, Fork-JEPA, matches predicted to measured differences, anchors the logged successor with behavior prediction, and adds a lookback head that keeps the predecessor recoverable, all at training time, leaving planning unchanged. On three visual control tasks, behavior-only training leaves the predicted action effect no better than a constant guess. Fork-JEPA makes it readable and raises planning success by up to 14\% over LeWM, its base model. Where the action response changes across hidden zones, it nearly doubles cross-zone success, and 1,024 fork pairs beat 1.2M extra behavior steps. Our project is available at https://fork-jepa.github.io/.
