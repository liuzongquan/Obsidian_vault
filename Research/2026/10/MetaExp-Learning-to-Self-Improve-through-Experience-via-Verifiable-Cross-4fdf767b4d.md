---
title: "MetaExp: Learning to Self-Improve through Experience via Verifiable Cross-Task Environment Scaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21492"
tags: ["MetaExp", "经验学习", "跨任务"]
---

# MetaExp: Learning to Self-Improve through Experience via Verifiable Cross-Task Environment Scaling

提出MetaExp用可控跨任务结构训练经验学习能力，在4956条轨迹上微调Qwen3.5-122B，SpreadsheetBench提升8.5分、AutomationBench提升14.8分。

[阅读原文](https://arxiv.org/abs/2610.21492)

## 内容

arXiv:2610.21492v1 Announce Type: new
Abstract: Language-model agents can accumulate interaction feedback, but reliably turning that feedback into reusable experience remains challenging. Existing methods either optimize external experience scaffolds or train experience-related behavior on specific task distributions, leaving open whether experience learning itself can become a transferable model capability. Training such a capability calls for supervision beyond isolated tasks, which mainly support in-episode problem solving rather than revealing what knowledge remains useful across episodes. In this work, we introduce MetaExp, a scalable framework that trains this capability through verifiable task families with controlled cross-task structure. Each family preserves a reusable factor while varying task-specific realizations, enabling transfer without direct solution reuse. We propose two complementary designs: Shared-Tool families keep black-box tools fixed across tasks to elicit operational experience, while Shared-Workflow families preserve latent procedures across changing realizations to elicit procedural experience. We scale environments under both designs, collect and filter sequential interaction trajectories, and fine-tune Qwen3.5-122B-A10B on 4,956 trajectories from 1,000 task families. With parameters frozen during downstream evolution, MetaExp improves by +8.5 points on SpreadsheetBench, peaks at +2.3 on APEX-Agents, and improves by +14.8 on AutomationBench. The gains persist under domain-excluded training, supporting experience learning as a transferable capability for continued non-parametric improvement after deployment.
