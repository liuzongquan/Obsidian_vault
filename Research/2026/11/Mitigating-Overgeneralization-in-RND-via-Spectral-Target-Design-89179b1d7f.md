---
title: "Mitigating Overgeneralization in RND via Spectral Target Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33850"
tags: ["RND", "谱目标设计", "强化学习"]
---

# Mitigating Overgeneralization in RND via Spectral Target Design

从核理论分析RND新颖性过泛化，提出谱目标设计并用RFF目标改善离线D4RL、在线Atari和机械臂操作表现。

[阅读原文](https://arxiv.org/abs/2611.33850)

## 内容

arXiv:2611.33850v1 Announce Type: cross
Abstract: Random Network Distillation (RND) is a scalable novelty signal for RL based on a fixed random target network and a trained predictor. However, it can overgeneralize: the predictor extrapolates the random target off the data manifold, causing novelty scores to collapse on unfamiliar inputs. This paper analyzes this failure through a kernel-theoretic lens. Under a GP target model and an NTK-regime predictor, we show that the RND novelty score is a cross-kernel residual variance: it is governed jointly by the target covariance kernel and the predictor NTK, rather than by either one alone. This identifies overgeneralization as spectral under-excitation. Motivated by this view, we formulate spectral target design as a principle for shaping RND novelty geometry. As a concrete instance, we replace the implicit random-network target with a bandwidth-controlled Random Fourier Feature (RFF) target, redistributing residual signal toward modes less attenuated by the predictor. Experiments on offline D4RL, online Atari, and Fetch manipulation benchmarks show improved novelty discrimination and downstream RL performance. The code for the RL implementation is available at https://github.com/tuuktuc86/RFF-RND.
