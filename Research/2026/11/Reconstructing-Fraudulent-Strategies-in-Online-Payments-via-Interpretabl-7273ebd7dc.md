---
title: "Reconstructing Fraudulent Strategies in Online Payments via Interpretable Inverse Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04819"
tags: ["PaySeqGen", "逆强化学习", "支付欺诈"]
---

# Reconstructing Fraudulent Strategies in Online Payments via Interpretable Inverse Reinforcement Learning

提出可解释逆强化学习框架PaySeqGen，从欺诈支付轨迹重建行为策略生成样本，Ant International真实场景验证有效。

[阅读原文](https://arxiv.org/abs/2611.04819)

## 内容

arXiv:2611.04819v1 Announce Type: new
Abstract: Payment fraud causes financial losses and undermines users' trust in web payment services. Although fraud detection is a critical defense for payment security, complex and diverse fraudulent behaviors can still evade detection. Generating fraud samples for data augmentation can broaden detectors' coverage of different fraud patterns. However, existing methods matching the distribution of transaction attributes alone do not ensure that generated sequences preserve the sequential relationships among transaction choices, payment feedback, and subsequent behavioral adjustments. To this end, we propose PaySeqGen, an interpretable inverse reinforcement learning framework that reconstructs fraud behavior policies from fraudsters' observed payment trajectories. We design a mechanism for constructing candidate actions to support plausible payment sequence generation while enabling exploration. The framework also learns interpretable behavioral rewards that capture fraudsters' preferences across different transaction contexts. By alternating between reward learning and policy optimization, the framework reconstructs policies that generate new fraud sequences for detector augmentation and learns interpretable rewards supporting sequential fraud-pattern analysis in real trajectories. Experiments in real-world payment scenarios at Ant International, a leading global digital payment provider, show that PaySeqGen outperforms state-of-the-art generative augmentation methods. Reward-based trajectory analysis also identifies fraud patterns of practical value, helping analyst locating suspicious segments and examine multistep fraud tactics. Evaluation in the deployed system of online payment further confirms its effectiveness.
