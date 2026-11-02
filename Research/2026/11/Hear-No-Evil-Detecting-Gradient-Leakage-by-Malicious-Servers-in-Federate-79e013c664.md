---
title: "Hear No Evil: Detecting Gradient Leakage by Malicious Servers in Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.20651"
tags: ["联邦学习", "梯度泄露", "客户端检测"]
---

# Hear No Evil: Detecting Gradient Leakage by Malicious Servers in Federated Learning

分析恶意服务器梯度泄露攻击的有效性与隐蔽性权衡，提出轻量客户端机制在本地训练前标记可疑全局模型更新。

[阅读原文](https://arxiv.org/abs/2506.20651)

## 内容

arXiv:2506.20651v1 Announce Type: cross
Abstract: Recent work has shown that gradient updates in federated learning (FL) can unintentionally reveal sensitive information about a client's local data. This risk becomes significantly greater when a malicious server manipulates the global model to provoke information-rich updates from clients. In this paper, we adopt a defender's perspective to provide the first comprehensive analysis of malicious gradient leakage attacks and the model manipulation techniques that enable them. Our investigation reveals a core trade-off: these attacks cannot be both highly effective in reconstructing private data and sufficiently stealthy to evade detection -- especially in realistic FL settings that incorporate common normalization techniques and federated averaging.
Building on this insight, we argue that malicious gradient leakage attacks, while theoretically concerning, are inherently limited in practice and often detectable through basic monitoring. As a complementary contribution, we propose a simple, lightweight, and broadly applicable client-side detection mechanism that flags suspicious model updates before local training begins, despite the fact that such detection may not be strictly necessary in realistic FL settings. This mechanism further underscores the feasibility of defending against these attacks with minimal overhead, offering a deployable safeguard for privacy-conscious federated learning systems.
