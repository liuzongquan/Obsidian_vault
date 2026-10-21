---
title: "MASC: Metal-Aware Sampling and Correction via Reinforcement Learning for Accelerated MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.00348"
tags: ["MASC", "MRI金属伪影", "强化学习"]
---

# MASC: Metal-Aware Sampling and Correction via Reinforcement Learning for Accelerated MRI

提出MASC强化学习框架，联合优化金属感知k空间采样与伪影校正，并构建配对仿真MRI数据集用于监督训练。

[阅读原文](https://arxiv.org/abs/2602.00348)

## 内容

arXiv:2602.00348v2 Announce Type: replace
Abstract: Metal implants in MRI cause severe artifacts that degrade image quality and hinder clinical diagnosis. Traditional approaches address metal artifact reduction (MAR) and accelerated MRI acquisition as separate problems. We propose MASC, a unified reinforcement learning framework that jointly optimizes metal-aware k-space sampling and artifact correction for accelerated MRI. To enable supervised training, we construct a paired MRI dataset using physics-based simulation, generating k-space data and reconstructions for phantoms with and without metal implants. This paired dataset provides simulated 3D MRI scans with and without metal implants, where each metal-corrupted sample has an exactly matched clean reference, enabling direct supervision for both artifact reduction and acquisition policy learning. We formulate active MRI acquisition as a sequential decision-making problem, where an artifact-aware Proximal Policy Optimization (PPO) agent learns to select k-space phase-encoding lines under a limited acquisition budget. The agent operates on undersampled reconstructions processed through a U-Net-based MAR network, learning patterns that maximize reconstruction quality. We further propose an end-to-end training scheme where the acquisition policy learns to select k-space lines that best support artifact removal while the MAR network simultaneously adapts to the resulting undersampling patterns. Experiments demonstrate that MASC's learned policies outperform conventional sampling strategies, and end-to-end training improves performance compared to using a frozen pre-trained MAR network, validating the benefit of joint optimization. Cross-dataset experiments on FastMRI with physics-based artifact simulation further confirm generalization to realistic clinical MRI data. The code and models of MASC have been made publicly available: https://github.com/hrlblab/masc
