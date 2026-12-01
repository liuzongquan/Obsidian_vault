---
title: "Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39784"
tags: ["Sleep-Time Training", "持续学习", "STT-Bench"]
---

# Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement

提出睡眠时训练STT，在用户离线期将交互经验固化为策略更新，并构建四天期STT-Bench验证跨会话改进。

[阅读原文](https://arxiv.org/abs/2611.39784)

## 内容

arXiv:2611.39784v1 Announce Type: cross
Abstract: Foundation agents are increasingly deployed as persistent personal assistants that serve the same user across many sessions, yet their policies typically remain frozen after deployment. Corrections, latent preferences, and effective strategies discovered through interaction remain largely external to the policy: at best logged externally and retrieved reactively or rely on extra inference-time computation, rather than internalized to proactively shape future behavior. We introduce Sleep-Time Training (STT), a modality-agnostic, proactive deployment-time learning paradigm that consolidates daily interaction experience into persistent policy updates before the user returns. However, deployment trajectories collected during active sessions are noisy and rarely successful, leaving standard outcome-based RL with almost no effective learning signal. STT overcomes this critical challenge in two stages: (i) an auxiliary model reconstructs environment-verified demonstrations for supervised fine-tuning, recalibrating action priors toward viable execution paths; (ii) iterative step repair localizes the earliest defective intermediate steps to construct original--repaired trajectory pairs, supplying dense, off-policy contrast for group-relative reinforcement learning. To evaluate continual adaptation across repeated sessions in a controlled stateful testbed, we build STT-Bench, a four-day benchmark comprising 20 multi-day base task families and 20 held-out generalization families under varying levels of preference disclosure. Across three model scales and two architectures, STT significantly outperforms baselines without increasing online inference cost. These gains persist across consecutive sleep cycles and transfer to unseen workflows, opening a new avenue for continual agent learning from deployment experience.
