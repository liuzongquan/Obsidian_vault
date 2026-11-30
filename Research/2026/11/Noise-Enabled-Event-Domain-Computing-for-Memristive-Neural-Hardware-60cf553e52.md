---
title: "Noise-Enabled Event-Domain Computing for Memristive Neural Hardware"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35442"
tags: ["忆阻器", "事件域计算", "CIFAR-10"]
---

# Noise-Enabled Event-Domain Computing for Memristive Neural Hardware

论文利用器件噪声直接产生随机二值事件实现神经网络计算，PreActResNet-18在CIFAR-10上达到92.67%，与高精度参考差0.20个百分点。

[阅读原文](https://arxiv.org/abs/2611.35442)

## 内容

arXiv:2611.35442v1 Announce Type: new
Abstract: Memristive crossbars perform vector-matrix multiplication efficiently in analog form, but the circuits surrounding the array offset much of this advantage. Here we use device noise to generate neuronal responses directly as stochastic binary events. Noisy comparison of array readout branches produces probabilistic firing events whose firing probability defines a smooth nonlinear response, and noisy competition among channels produces mutually exclusive selection events whose frequencies follow a Softmax-like distribution. Because the response curves are set by noise statistics and thresholds, no explicit activation-function evaluation is required. Finite-observation gradient gates and two-sample selection estimators connect both event types to backpropagation. On CIFAR-10 with PreActResNet-18, a network trained and inferred entirely with these events reaches 92.67% accuracy under 50-vote inference, within 0.20 percentage points of the 92.87% high-precision reference. With a numerical memristor model, device-aware training remains effective under bounded, discrete, nonlinear conductance updates, and limited endurances. Competitive selection events support base training and supervised fine-tuning of a 12-layer Transformer. These results establish device noise as a resource for neural computation and learning, removing reliance on multibit conversion and explicit activation-function evaluation at the array interface.
