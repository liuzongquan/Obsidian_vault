---
title: "Order Sensitivity in Multiview Diffusion Models for Set-Novel View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00484"
tags: ["输入顺序", "多视图扩散", "新视角合成"]
---

# Order Sensitivity in Multiview Diffusion Models for Set-Novel View Synthesis

发现多视图扩散模型对输入视图与目标位姿的顺序敏感，仅按相机位姿做免训练重排序即可提升渲染保真度。

[阅读原文](https://arxiv.org/abs/2612.00484)

## 内容

arXiv:2612.00484v1 Announce Type: new
Abstract: From a few photographs of a scene, generative models can now render views from unobserved viewpoints. In set novel-view synthesis, the input views have no natural order, and the output should, in principle, not depend on the order in which they are presented. Yet the models most widely used for the task process their input views as a sequence. We show that the ordering of the input views and target poses in the model's context alone changes visual fidelity by as much as the differences reported between competing methods. Across different architectures evaluated under a single protocol, this sensitivity appears in models that anchor their camera-pose representation to a designated reference view, and is largely absent in models that do not. Unlike the model or the training dataset, the ordering is a choice available at inference time. A training-free reordering, computed from the camera poses alone, improves the fidelity of the rendered views, and the improvement persists when the views are distilled into a 3D Gaussian Splatting reconstruction. For sequence-based models, a benchmark score therefore reflects both the context ordering and the model itself. In this paper, we characterize this dependence across five architectures, relate it to the representation of camera poses, and show how the choice of ordering can yield a fidelity gain without additional model evaluations.
