---
title: "RoboTalk: Learning Multi-Robot Communication and Coordination from Multimodal Demonstrations"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.23997"
tags: ["RoboTalk", "多机器人协同", "多模态演示"]
---

# RoboTalk: Learning Multi-Robot Communication and Coordination from Multimodal Demonstrations

发布RoboTalk数据生成管线与7,950条多模态轨迹，微调小VLM后新任务成功率从约2%提升至77%。

[阅读原文](https://arxiv.org/abs/2609.23997)

## 内容

arXiv:2609.23997v2 Announce Type: replace-cross
Abstract: Multi-robot collaboration could enable more efficient and scalable solutions to complex robotic tasks, but collaboration under partial observability remains challenging. Natural-language communication offers a promising approach to coordinating robots under partial observability. However, in decentralized manipulation, jointly learning explicit inter-robot communication and skill-level action selection from multimodal demonstrations remains underexplored for small vision-language models (VLMs) intended for on-device deployment. To address this gap, we introduce RoboTalk, a synthetic data-generation pipeline and dataset of 7,950 multimodal trajectories spanning 53 mobile-manipulation kitchen tasks for training small VLMs to communicate and coordinate. The dataset includes a leader-follower planning protocol, tool calls (perception, manipulation, navigation, and communication), rationale traces, and diversified natural-language communication. Fine-tuning open-source models on our dataset can reach 77% success on novel held-out tasks, a significant improvement over the untuned open source models, which had a success rate of around ~2%.
