---
title: "PMTRM: Pseudo-Memory Temporal Re-encoding Module for Embodied Policy Learning"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11168"
tags: ["PMTRM", "伪记忆", "具身策略"]
---

# PMTRM: Pseudo-Memory Temporal Re-encoding Module for Embodied Policy Learning

提出仅7.61M参数的伪记忆时序重编码模块，缓解机器人操作中的相位歧义，提升仿真与真机成功率。

[阅读原文](https://arxiv.org/abs/2610.11168)

## 内容

arXiv:2610.11168v1 Announce Type: cross
Abstract: Robotic manipulation often contains repeated motions whose local observations look similar at different phases. When these phases require different actions, a policy that relies mainly on the current observation may repeat completed motions or switch phases at the wrong time. To address this phase ambiguity, we present the Pseudo-Memory Temporal Re-encoding Module (PMTRM), a lightweight plug-in module with only 7.61M parameters that encodes a bounded history of executed states and actions into a latent sequence for existing policies. To help distinguish phases, a temporal heterogeneity objective penalizes positive similarity between distant positions in this sequence, while anchor and reconstruction losses preserve information needed for action prediction. The reconstruction decoder is used only during training, leaving the temporal re-encoder to supply history to the policy at inference. We train the module progressively on synthetic sequences and robot data, then jointly with the policy, using temporal masking to accommodate partial histories. This integration retains the original action head and action space and adds auxiliary losses to the original policy loss. Experiments with multiple policy backbones in simulation and on a real robot show improved task success on tasks with phase ambiguity, with little additional computation.
