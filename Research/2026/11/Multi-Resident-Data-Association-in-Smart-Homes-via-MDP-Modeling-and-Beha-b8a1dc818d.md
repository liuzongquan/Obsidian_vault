---
title: "Multi-Resident Data Association in Smart Homes via MDP Modeling and Behavior Cloning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06296"
tags: ["数据关联", "MDP建模", "行为克隆"]
---

# Multi-Resident Data Association in Smart Homes via MDP Modeling and Behavior Cloning

论文将智能家居多住户数据关联建模为MDP并用行为克隆求解，优于现有基线。

[阅读原文](https://arxiv.org/abs/2611.06296)

## 内容

arXiv:2611.06296v1 Announce Type: new
Abstract: Ambient sensors offer a privacy-preserving solution for activity recognition in smart homes, yet they face a critical challenge in multi-resident environments known as Data Association, which aims to identify the resident triggering a specific anonymous sensor event. Existing approaches fundamentally fail to maintain global consistency by often yielding conflicting associations for silent residents. Additionally, these methods frequently suffer from severe trajectory fragmentation caused by the ontological mismatch of applying continuous physical motion models to discrete logical behaviors. To address these limitations, we propose a novel framework that reformulates data association as a sequential decision-making task within a Markov Decision Process (MDP). We solve the defined MDP via Behavior Cloning (BC) to avoid complex reward engineering by directly learning from expert demonstrations. We instantiate the policy using two complementary architectures, including a lightweight Transformer that treats association as a multi-label classification task over linearized event histories, and a fine-tuned Large Language Model (LLM) that reformulates the problem as conditional text generation to leverage pre-trained semantic knowledge. Extensive evaluations on three diverse datasets demonstrate that our approach significantly outperforms state-of-the-art baselines, particularly in resolving concurrent multi-resident events. Furthermore, the LLM-based policy shows preliminary cross-environment transfer potential under benchmark settings, while its robustness in real deployments still requires further validation.
