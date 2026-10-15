---
title: "Boosting Transferable Adversarial Attacks against Deep Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06083"
tags: ["DRL对抗攻击", "迁移攻击", "轨迹级优化"]
---

# Boosting Transferable Adversarial Attacks against Deep Reinforcement Learning

研究深度强化学习的迁移式黑盒攻击，发现移植图像分类攻击仅与同预算随机噪声相当，提出的轨迹级攻击在CartPole-v1上优于逐步攻击。

[阅读原文](https://arxiv.org/abs/2610.06083)

## 内容

arXiv:2610.06083v3 Announce Type: replace-cross
Abstract: Most adversarial attacks on deep reinforcement learning (DRL) assume white-box access to the victim policy, which rarely holds in practice. This paper studies transfer-based black-box attacks on DRL: the attacker crafts observation perturbations on a white-box surrogate agent and feeds them to an unknown victim. We formulate the attack as return minimization under a per-step perturbation budget. We first show that transplanting transferable image-classification attacks (FGSM, MI-FGSM, and NI-FGSM) with a per-step objective yields perturbations that transfer but are no stronger than random noise of the same budget. We then propose a trajectory-level attack that optimizes a sequence of perturbations over a receding horizon through a differentiable model of the environment and a temperature-smoothed surrogate policy, with the same optimizers. On CartPole-v1 with ten DQN and DDQN agents and 100 surrogate--victim pairs, the trajectory-level attack outperforms per-step attacks and random noise in the white-box, cross-model, and cross-algorithm settings.
