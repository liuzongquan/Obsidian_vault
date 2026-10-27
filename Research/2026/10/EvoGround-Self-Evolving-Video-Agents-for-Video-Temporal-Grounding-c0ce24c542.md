---
title: "EvoGround: Self-Evolving Video Agents for Video Temporal Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.13803"
tags: ["EvoGround", "视频时序定位", "自进化智能体"]
---

# EvoGround: Self-Evolving Video Agents for Video Temporal Grounding

提出双自进化智能体EvoGround，无需任务标注即可在五项视频时序定位基准上媲美监督模型。

[阅读原文](https://arxiv.org/abs/2605.13803)

## 内容

arXiv:2605.13803v2 Announce Type: replace
Abstract: Video temporal grounding (VTG) takes an untrimmed video and a natural-language query as input and localizes the temporal moment that best matches the query. Existing methods rely on large, task-specific datasets requiring costly manual annotation. We introduce EvoGround, a framework of two coupled self-evolving agents, a \textit{proposer} and a \textit{solver}, that learn temporal grounding from raw videos without any task-specific annotations. The proposer generates query--moment pairs from raw videos, while the solver learns to ground them and feeds back signals that improve the proposer in return. Through this self-reinforcing reinforcement-learning loop, the two agents are initialized from the \emph{same} backbone and mutually improve across iterations. Trained on 2.5K unlabeled videos, EvoGround matches or surpasses most fully supervised models across five VTG benchmarks, while emerging as a state-of-the-art fine-grained video captioner. We publicly release all resources at https://minjoong507.github.io/projects/EvoGround/.
