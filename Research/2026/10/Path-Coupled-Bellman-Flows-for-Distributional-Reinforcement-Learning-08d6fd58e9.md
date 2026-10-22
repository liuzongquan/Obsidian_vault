---
title: "Path-Coupled Bellman Flows for Distributional Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.08253"
tags: ["PCBF", "分布式RL", "流匹配"]
---

# Path-Coupled Bellman Flows for Distributional Reinforcement Learning

提出路径耦合Bellman流PCBF，用流匹配学习连续时间回报分布，提升保真度与训练稳定性。

[阅读原文](https://arxiv.org/abs/2605.08253)

## 内容

arXiv:2605.08253v3 Announce Type: replace-cross
Abstract: Distributional reinforcement learning (DRL) models the full return distribution, but existing finite-support or quantile-based methods rely on projections, while recent flow-based approaches can suffer from \emph{boundary mismatch} at the flow source or from \emph{high-variance} bootstrapping when current and successor noises are independent. We propose Path-Coupled Bellman Flows (PCBF), a continuous-time DRL method that learns return distributions with flow matching using \textbf{source-consistent Bellman-coupled paths}: the current path starts from the required base prior at $t{=}0$, reaches the Bellman target at $t{=}1$, and maintains a pathwise affine relation to the successor flow at intermediate times (without requiring time-$t$ marginals to satisfy a distributional Bellman fixed point for all $t$). PCBF couples current and successor return flows through shared base noise and uses a $\lambda$-parameterized control-variate target: $\lambda{=}0$ recovers an unbiased sample Bellman target, while $\lambda{>}0$ trades controlled bias for variance reduction. Experiments on analytically tractable MRPs, OGBench, and D4RL show improved distributional fidelity and training stability, and competitive offline RL performance.
