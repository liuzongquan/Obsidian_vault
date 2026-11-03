---
title: "Bi-directional digital twin prototype anchoring with multi-periodicity learning for few-shot fault diagnosis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.07054"
tags: ["数字孪生", "故障诊断", "小样本"]
---

# Bi-directional digital twin prototype anchoring with multi-periodicity learning for few-shot fault diagnosis

提出双向孪生域原型锚定与多周期特征学习框架，在异步电机有限元数字孪生上验证少量目标样本下的故障诊断迁移。

[阅读原文](https://arxiv.org/abs/2603.07054)

## 内容

arXiv:2603.07054v2 Announce Type: replace
Abstract: Intelligent fault diagnosis (IFD) typically requires abundant labeled data, which are difficult to obtain from physical assets in practical industrial applications. Digital twins (DTs) provide a promising alternative by generating labeled simulation data, while most existing DT-assisted diagnosis methods rely on domain adaptation and still require considerable unlabeled target-domain data. To enable diagnostic knowledge transfer when only a few labeled target samples are available, this paper proposes a bi-directional DT prototype anchoring framework with multi-periodicity learning for few-shot fault diagnosis. The model is first meta-trained in the DT virtual space to acquire transferable diagnostic knowledge and is then adapted to the physical asset through test-time adaptation. To improve cross-domain adaptation under extremely limited target data, a bidirectional twin-domain prototype anchoring strategy is developed to mutually constrain the source- and target-domain class representations, while covariance-guided augmentation is introduced to improve the robustness of target prototype estimation. In addition, a multi-periodicity feature learning module is designed to capture the intrinsic periodic characteristics of motor current signals. A finite-element-based DT of an asynchronous motor is constructed for experimental validation under three rotational speeds and multiple few-shot settings. The experimental results show that the proposed method outperforms representative comparison methods, while the ablation studies verify the effectiveness of the components. These results demonstrate the potential of the proposed framework for DT-to-asset diagnostic knowledge transfer under severely limited target-domain data.
