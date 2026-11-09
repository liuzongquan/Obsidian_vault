---
title: "Model-based learning for DoA estimation and array calibration via continuous sparse recovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09263"
tags: ["波达方向估计", "阵列校准", "稀疏恢复"]
---

# Model-based learning for DoA estimation and array calibration via continuous sparse recovery

论文提出基于同步正交匹配追踪与投影梯度下降的联合阵列校准与波达方向估计方法，仿真可补偿严重增益相位与位置误差。

[阅读原文](https://arxiv.org/abs/2611.09263)

## 内容

arXiv:2611.09263v1 Announce Type: new
Abstract: Direction of arrival (DoA) estimation, a classical signal processing problem, has experienced renewed interest with the advent of integrated sensing and communication (ISAC). While decades of research have yielded highly accurate DoA estimators, hardware impairments have frequently been neglected, despite degrading both DoA estimation accuracy and downstream communication performance in ISAC systems. This work introduces a joint array calibration and DoA estimation method based on the simultaneous orthogonal matching pursuit (SOMP) algorithm, following the model-based machine learning paradigm. The proposed method enables the calibration of antenna arrays subject to severe gain-phase and antenna location impairments through projected gradient descent (PGD), with either supervised or unsupervised objectives. Additionally, DoA estimation is enhanced by extending SOMP to continuous dictionaries via PGD refinement steps. Simulation results demonstrate that the proposed method enables efficient hardware impairment compensation, even without labeled samples, while outperforming conventional sparse recovery and subspace-based DoA estimation baselines.
