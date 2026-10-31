---
title: "ETA-Motion: Efficient Topology-Agnostic Motion Diffusion via Sparse Joint Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38259"
tags: ["ETA-Motion", "拓扑无关", "稀疏关节"]
---

# ETA-Motion: Efficient Topology-Agnostic Motion Diffusion via Sparse Joint Learning

提出基于稀疏关节学习与语义关节嵌入的拓扑无关动作扩散框架，在提升效率的同时泛化到未见骨架。

[阅读原文](https://arxiv.org/abs/2610.38259)

## 内容

arXiv:2610.38259v1 Announce Type: new
Abstract: Topology-agnostic motion generation aims to synthesize motions for diverse characters with arbitrary skeletons. Unlike conventional motion generation, which assumes a fixed skeletal template, this setting must handle diverse joint configurations and inconsistent joint semantics across characters. Existing methods address this challenge through dense full-joint modeling, which incurs substantial computational cost and hinders learning transferable motion patterns across diverse skeletal topologies. We present ETA-Motion, a topology-agnostic motion generation framework based on sparse joint learning. Instead of learning motion from all joints, our method uses a compact subset of joints to reduce redundancy and trains the motion generator on the resulting sparse skeleton. To facilitate correspondence across diverse topologies, we introduce semantic joint embeddings that combine textual and visual cues, together with topology-aware training objectives for preserving skeletal structure. Although ETA-Motion is trained only on sparse skeletal observations, it supports full-skeleton motion generation during inference. Experimental results demonstrate that ETA-Motion outperforms existing topology-agnostic baselines while significantly improving efficiency and generalization to unseen motions and unseen topologies.
