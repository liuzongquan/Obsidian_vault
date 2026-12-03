---
title: "Trajectory Drift Guides Dynamic Inference for Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02943"
tags: ["DriftIR", "轨迹漂移", "图像复原"]
---

# Trajectory Drift Guides Dynamic Inference for Image Restoration

论文提出DriftIR，用采样过程中预测清晰估计的时序变化即轨迹漂移引导提交与重遮蔽决策，实现无需额外监督的动态推理图像复原。

[阅读原文](https://arxiv.org/abs/2612.02943)

## 内容

arXiv:2612.02943v1 Announce Type: new
Abstract: Image restoration is spatially heterogeneous: regions within the same degraded image can differ substantially in content complexity, degradation severity, and recoverable information. However, iterative generative restorers typically apply a shared sampling or decoding schedule to all spatial locations, without adapting regional updates to their evolving restoration states. Existing adaptive approaches often rely on auxiliary learned predictors or architectures explicitly designed for spatially varying computation. We ask whether spatial adaptation can instead be driven directly by intermediate states already produced during inference. To this end, we introduce Trajectory-Drift-Guided Image Restoration (DriftIR), a continuous masked-autoregressive restoration framework with trajectory-guided dynamic inference. At each outer autoregressive round, a conditional diffusion token head generates continuous latent proposals for the currently masked positions and exposes a sequence of predicted-clean estimates during the same sampling pass. We define the temporal variation of these estimates as \emph{trajectory drift} and use it to guide commit--remask decisions: proposals with lower trajectory drift are committed as visible context, whereas the remaining positions stay masked and receive new proposals in subsequent rounds under updated context. This inference-only policy requires neither policy-specific supervision nor a separately trained confidence or routing model. Extensive experiments show that DriftIR achieves competitive restoration quality against strong existing methods and outperforms static DriftIR inference across all reported quality metrics at comparable inference time.
