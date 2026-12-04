---
title: "Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05434"
tags: ["Weights2Fix", "权重编辑", "基础设施分割"]
---

# Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights

Weights2Fix让LLM智能体无梯度编辑分割网络权重，修复131个受损网络中的73%。

[阅读原文](https://arxiv.org/abs/2612.05434)

## 内容

arXiv:2612.05434v1 Announce Type: new
Abstract: Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on five tasks across eleven infrastructure, disaster and land-cover datasets. The agent restored 73% of 131 damaged networks, against 14% for a rule-based repair, retained more accuracy than training-free quantisation and pruning in most cases and, given normalisation recalibration as a tool, was the best adaptation method in 19 of 30 cases, using a small set of labelled images of the new condition. It outperformed an equal-budget random search in 181 of 225 cases, but barely improved healthy, well-trained networks.
