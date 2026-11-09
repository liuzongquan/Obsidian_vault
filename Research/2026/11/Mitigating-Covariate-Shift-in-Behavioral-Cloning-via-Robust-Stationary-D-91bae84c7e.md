---
title: "Mitigating Covariate Shift in Behavioral Cloning via Robust Stationary Distribution Correction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09371"
tags: ["DrilDICE", "离线模仿学习", "协变量偏移"]
---

# Mitigating Covariate Shift in Behavioral Cloning via Robust Stationary Distribution Correction

提出DrilDICE，用分布鲁棒与平稳分布校正缓解行为克隆的协变量偏移。

[阅读原文](https://arxiv.org/abs/2611.09371)

## 内容

arXiv:2611.09371v1 Announce Type: cross
Abstract: We consider offline imitation learning (IL), which aims to train an agent to imitate from the dataset of expert demonstrations without online interaction with the environment. Behavioral Cloning (BC) has been a simple yet effective approach to offline IL, but it is also well-known to be vulnerable to the covariate shift resulting from the mismatch between the state distributions induced by the learned policy and the expert policy. Moreover, as often occurs in practice, when expert datasets are collected from an arbitrary state distribution instead of a stationary one, these shifts become more pronounced, potentially leading to substantial failures in existing IL methods. Specifically, we focus on covariate shift resulting from arbitrary state data distributions, such as biased data collection or incomplete trajectories, rather than shifts induced by changes in dynamics or noisy expert actions. In this paper, to mitigate the effect of the covariate shifts in BC, we propose DrilDICE, which utilizes a distributionally robust BC objective by employing a stationary distribution correction ratio estimation (DICE) to derive a feasible solution. We evaluate the effectiveness of our method through an extensive set of experiments covering diverse covariate shift scenarios. The results demonstrate the efficacy of the proposed approach in improving the robustness against the shifts, outperforming existing offline IL methods in such scenarios.
