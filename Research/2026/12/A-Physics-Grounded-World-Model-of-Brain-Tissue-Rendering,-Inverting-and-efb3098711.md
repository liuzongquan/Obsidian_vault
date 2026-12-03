---
title: "A Physics-Grounded World Model of Brain Tissue: Rendering, Inverting and Intervening on Microstructure in MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02861"
tags: ["MRI世界模型", "神经算子", "逆渲染"]
---

# A Physics-Grounded World Model of Brain Tissue: Rendering, Inverting and Intervening on Microstructure in MRI

论文构建脑组织物理世界模型，用神经算子渲染多回波MRI信号并逆渲染铁、髓鞘与自由水，可用于生成健康孪生与规划扫描序列。

[阅读原文](https://arxiv.org/abs/2612.02861)

## 内容

arXiv:2612.02861v1 Announce Type: new
Abstract: An MRI scan can be read as a rendering of tissue microstructure: the signal of a millimeter voxel comes from micrometer-scale sources such as storage iron, myelin sheaths and water. We build a physics-grounded world model of brain tissue that can be rendered, inverted and intervened on. A neural operator, trained on 100K simulated microstructures at 0.2 um, renders multi-echo gradient-echo magnitude and magnetic susceptibility from a voxel's tissue state, including its dependence on fiber orientation. It reproduces the orientation dependence of the white-matter decay rate measured in three cohorts (1,379 scans). Inverse rendering (a learned initialization followed by a physics fit) recovers iron, myelin and free-water maps; it outperforms classical and learned baselines on synthetic brains under noise, protocol and generator shifts, and its maps agree with histology in an ex vivo multiple-sclerosis brain. Intervening on the inferred tissue state through a label-free disease stage produces model-based healthy twins. On synthetic pairs where the true healthy scan is known, physics twins are more accurate than tissue-space, image-to-image and flow-matching twins at every training-set size, and their change error is only 0.03-0.07 above that of an oracle given each subject's true regional change. The model is differentiable, so it can also plan MRI acquisitions: Cramer-Rao bounds rank echo schedules for tissue-specific targets, and refitting in vivo scans with retrospectively removed echoes confirms the predicted ranking (Spearman correlation = 0.92). In Alzheimer's disease, the model attributes signal changes to iron, myelin and water and reveals changes of opposite sign that decay rate alone does not show.
