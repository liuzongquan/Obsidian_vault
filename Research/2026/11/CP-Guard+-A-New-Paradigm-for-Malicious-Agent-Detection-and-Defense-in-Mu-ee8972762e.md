---
title: "CP-Guard+: A New Paradigm for Malicious Agent Detection and Defense in Multi-Agent Collaborative Perception"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.07807"
tags: ["CP-Guard+", "协同感知", "恶意代理检测"]
---

# CP-Guard+: A New Paradigm for Malicious Agent Detection and Defense in Multi-Agent Collaborative Perception

提出CP-Guard+，用双中心对比损失扩大良性与恶意特征间距，并发布CP-GuardBench数据集。

[阅读原文](https://arxiv.org/abs/2502.07807)

## 内容

arXiv:2502.07807v3 Announce Type: replace-cross
Abstract: Collaborative perception (CP) is a promising approach for safe connected and autonomous driving that enables multiple connected and autonomous vehicles (CAVs) to share sensing information with each other to enhance perception performance. For example, occluded objects can be detected, and the sensing range can be extended. However, compared with single-agent perception, the openness of a CP system makes it more vulnerable to malicious agents and attackers, who can inject malicious information to mislead the perception of an ego CAV, resulting in severe risks for the safety of autonomous driving systems. To mitigate the vulnerability of CP systems, we first propose a new paradigm for malicious agent detection that effectively identifies malicious agents at the feature level without requiring verification of final perception results, significantly reducing computational overhead. Building on this paradigm, we introduce CP-GuardBench, the first comprehensive dataset for training and evaluating various malicious agent detection methods for CP systems. Furthermore, we develop a robust defense method called CP-Guard+, which enhances the margin between the representations of benign and malicious features through a carefully designed dual-centered contrastive loss. Finally, we conduct extensive experiments on both CP-GuardBench and V2X-Sim, and the results demonstrate the superiority of CP-Guard+.
