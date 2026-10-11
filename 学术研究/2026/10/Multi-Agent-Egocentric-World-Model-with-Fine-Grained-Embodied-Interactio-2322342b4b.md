---
title: "Multi-Agent Egocentric World Model with Fine-Grained Embodied Interaction"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 84
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12299"
tags: ["ME-World", "多智能体", "世界模型"]
---

# Multi-Agent Egocentric World Model with Fine-Grained Embodied Interaction

提出ME-World多智能体第一人称世界模型，联合去噪多视角流并引入共享世界一致性指标。

[阅读原文](https://arxiv.org/abs/2610.12299)

## 内容

arXiv:2610.12299v1 Announce Type: cross
Abstract: Egocentric world models predict first-person observations conditioned on an agent's actions, but most focus on a single agent. Real embodied settings often involve multiple agents that act and interact within a shared environment. Existing multi-agent world models rely on coarse actions like locomotion, camera control, or discrete commands, leaving fine-grained embodied interactions underexplored. We formulate multi-agent egocentric world modeling as synchronized ego-stream generation for multiple agents interacting through fine-grained actions in a shared world. This requires cross-view action consistency, shared-environment consistency, and consistent propagation of interaction-induced state updates. We propose Multi-agent Egocentric World Model (ME-World), which jointly denoises multiple ego streams in a shared token sequence, conditions each stream on all agents' target-view poses, and grounds generation with shared environment memory. We train and evaluate on real and synthetic multi-agent data and introduce shared-world consistency metrics for environment, update, and identity consistency. Experiments show ME-World improves shared-world consistency, action control, identity preservation, and video quality over existing methods.
