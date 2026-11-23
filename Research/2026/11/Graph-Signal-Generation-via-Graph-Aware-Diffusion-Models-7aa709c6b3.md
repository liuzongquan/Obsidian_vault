---
title: "Graph Signal Generation via Graph-Aware Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27826"
tags: ["图扩散", "MASS", "图信号生成"]
---

# Graph Signal Generation via Graph-Aware Diffusion Models

提出图感知扩散GAD与MASS调度，在推荐、交通插补和预测任务上提升效果。

[阅读原文](https://arxiv.org/abs/2611.27826)

## 内容

arXiv:2611.27826v1 Announce Type: cross
Abstract: Many signals are defined on the nodes of a graph, such as traffic flow at road sensors or user purchases of related products. They are often partly observed, and learning their distribution enables imputing missing values and forecasting future ones. Diffusion models learn such distributions, but their forward noise is independent across nodes and does not depend on the graph. We introduce graph-aware diffusion (GAD), whose forward process is a heat diffusion on the graph driven by Gaussian noise. In the graph Fourier basis, the forward transition is a scalar Gaussian channel at each frequency. With a shared diffusion rate, high graph frequencies are attenuated faster than low ones. We propose Mode-Adaptive SNR Scheduling (MASS), which assigns each graph frequency its own diffusion rate and keeps all of them at the same SNR. For graph-stationary signals, MASS equalizes the normalized error of the optimal linear denoiser across frequencies. We bound reverse-SDE stiffness as a function of the (shifted) Laplacian's condition number, with a logarithmic upper bound for MASS and a linear lower bound for shared rates. GAD with MASS improves recommendation accuracy by 5-19%, reduces traffic-imputation RMSE by up to 7.8% with half as many reverse steps, and improves forecasting MAE and RMSE using only 3 reverse steps.
