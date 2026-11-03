---
title: "Beyond Next-Observation Prediction: Agent-Authored World Modeling for Sequential Decision Making"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.25421"
tags: ["AAWM", "世界建模", "决策导向监督"]
---

# Beyond Next-Observation Prediction: Agent-Authored World Modeling for Sequential Decision Making

提出Agent自撰世界建模AAWM，以决策需求而非下一观测构造训练监督。

[阅读原文](https://arxiv.org/abs/2606.25421)

## 内容

arXiv:2606.25421v2 Announce Type: replace
Abstract: Recent studies on world modeling for Large Language Model (LLM) agents typically formulate the learning objective as next-observation prediction. However, this objective ties supervision to what a transition happens to reveal, which may omit the dynamics most relevant to the agent's current decision. To bridge this gap, we propose Agent-Authored World Modeling (AAWM), a training procedure that constructs supervision from the policy's own decision needs. Specifically, at each state, the agent identifies what it needs to understand about the environment before acting. These needs drive the retrieval of relevant transition evidence across trajectories, which is then synthesized into training targets that capture decision-oriented dynamics instead of reconstructing the next observation. This aligns the training objective with the dynamics the policy needs before acting, not with the contents of the next observation. Experimental results validate the effectiveness of AAWM across multiple environments and training settings. These results show that decision-aware world-model targets provide a more effective learning signal than next-observation prediction.
