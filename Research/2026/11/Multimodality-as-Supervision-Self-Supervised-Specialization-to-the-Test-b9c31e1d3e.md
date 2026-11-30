---
title: "Multimodality as Supervision: Self-Supervised Specialization to the Test Environment via Multimodality"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14721"
tags: ["跨模态自监督", "测试空间训练", "机器人感知"]
---

# Multimodality as Supervision: Self-Supervised Specialization to the Test Environment via Multimodality

提出Test-Space Training设定，在部署空间采集多模态数据做自监督预训练，可超越互联网规模预训练基线。

[阅读原文](https://arxiv.org/abs/2607.14721)

## 内容

arXiv:2607.14721v2 Announce Type: replace
Abstract: Cross-modal learning, i.e., learning to predict one modality from another, leverages multimodality as a source of self-supervision. Many practical applications, such as deploying a household robot, involve devices equipped with a rich set of sensors that can collect multimodal data in their deployment environment. Prior work has studied cross-modal learning on pre-collected internet-based datasets. However, these datasets provide only a fixed set of observations and no access to the underlying physical environments from which additional viewpoints or modalities could be acquired. We study cross-modal learning in a setup where a multisensory agent moves through the physical world and collects multimodal data. This gives us control over multimodal data collection, including the agent's operating space, viewpoints, amount of data, and available modalities. Within this setup, a particularly interesting instantiation arises when we restrict the agent's world to a single physical space. We call this the test space, and perform both self-supervised pre-training and evaluation within it. This results in a specialization setup in which the representation is developed for a specific test space. We call this Test-Space Training (TST). We find that cross-modal learning on rich multimodal test-space data enables TST to achieve state-of-the-art performance in that space, outperforming generalist baselines pre-trained on large-scale internet-based datasets. This reduces the need for external internet-scale pre-training datasets where the deployment environment is known. We further study the trade-off between scaling external data and scaling modalities and observe that in our setup, additional modalities can substitute for more external unimodal data. Finally, varying pre-training data enables a trade-off between a model's ability to specialize to a test space and generalize to held-out spaces.
