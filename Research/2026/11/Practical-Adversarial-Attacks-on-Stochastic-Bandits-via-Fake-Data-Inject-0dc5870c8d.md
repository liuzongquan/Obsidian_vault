---
title: "Practical Adversarial Attacks on Stochastic Bandits via Fake Data Injection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.21938"
tags: ["赌博机", "假数据注入", "对抗攻击"]
---

# Practical Adversarial Attacks on Stochastic Bandits via Fake Data Injection

提出假数据注入威胁模型，在幅度与时间约束下攻击随机赌博机，使其近乎总选目标臂。

[阅读原文](https://arxiv.org/abs/2505.21938)

## 内容

arXiv:2505.21938v4 Announce Type: replace-cross
Abstract: Adversarial attacks on stochastic bandits have traditionally relied on some unrealistic assumptions, such as per-round reward manipulation and unbounded perturbations, limiting their relevance to real-world systems. We propose a more practical threat model, Fake Data Injection, which reflects realistic adversarial constraints: the attacker can inject only a limited number of bounded fake feedback samples into the learner's history, simulating legitimate interactions. We design effective attack strategies under this model, explicitly addressing both magnitude constraints (on reward values) and temporal constraints (on when and how often data can be injected). Our theoretical analysis shows that these attacks can mislead a class of bandit algorithms into selecting a target arm in nearly all rounds while incurring only sublinear attack cost. Experiments on synthetic and real-world datasets validate the effectiveness of our strategies, revealing vulnerabilities in stochastic bandit algorithms under practical adversarial scenarios.
