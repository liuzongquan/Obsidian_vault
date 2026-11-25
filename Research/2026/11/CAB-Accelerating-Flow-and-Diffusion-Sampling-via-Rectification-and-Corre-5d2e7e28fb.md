---
title: "CAB: Accelerating Flow and Diffusion Sampling via Rectification and Corrected Adams-Bashforth"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16736"
tags: ["CAB", "采样加速", "Adams-Bashforth"]
---

# CAB: Accelerating Flow and Diffusion Sampling via Rectification and Corrected Adams-Bashforth

提出免训练采样器CAB，用校正的Adams-Bashforth多步预测，在6-20步低NFE区间改善质量与步数权衡。

[阅读原文](https://arxiv.org/abs/2605.16736)

## 内容

arXiv:2605.16736v3 Announce Type: replace
Abstract: Flow and diffusion models achieve high-fidelity, high-resolution image synthesis, but often require many function evaluations (NFEs) at sampling time. Existing acceleration methods either require additional training through distillation or rely on training-free high-order solvers, and both can degrade sample quality at low NFE budgets. We propose CAB (Corrected Adams-Bashforth), a training-free sampler that accelerates both flow and diffusion models. CAB first transforms the sampling dynamics to a common rectified coordinate system, and then applies a multistep Adams-Bashforth predictor augmented with a simple correction term based on past velocity evaluations and therefore incurs no additional NFEs. The resulting method is simple, has the same algorithmic form across model classes, and has at least third-order local truncation error and second-order global error. Experiments on pretrained flow and diffusion models, including class-conditional and large-scale text-to-image benchmarks, show that CAB improves quality-NFE trade-offs in the low-step regime of 6-20 NFEs. It also remains competitive with strong training-free samplers at higher step counts across most tested models. The official implementation is available at https://github.com/Anuska-Roy/CAB.
