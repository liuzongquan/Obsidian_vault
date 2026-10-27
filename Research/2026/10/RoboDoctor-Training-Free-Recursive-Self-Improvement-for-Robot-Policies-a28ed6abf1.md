---
title: "RoboDoctor: Training-Free Recursive Self-Improvement for Robot Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35604"
tags: ["RoboDoctor", "免训练自改进", "机器人策略"]
---

# RoboDoctor: Training-Free Recursive Self-Improvement for Robot Policies

连接诊断、落地动作与持久经验的免训练框架，在54个仿真任务上平均分57.10，原生成功率49.44%。

[阅读原文](https://arxiv.org/abs/2610.35604)

## 内容

arXiv:2610.35604v1 Announce Type: cross
Abstract: Generalist robot policies and language-model agents provide complementary capabilities, but completing a task also requires adapting their use to the consequences of physical interaction. We study execution as a locus of adaptation: feedback guides the current action and supplies evidence for revising subsequent decisions under fixed model weights. We introduce RoboDoctor, a training-free framework that connects diagnosis, grounded action, and persistent experience across three revision targets. The harness allocates control between policy and agent; intervention determines when to assist while preserving useful policy behavior; and operation refines physical methods through observed effects. Linked experience records retain the reason for a decision, the attempted method, its outcome, and conditions for reuse. On a curated archive of 54 RoboDojo-Sim task entries, RoboDoctor achieves a five-dimension mean score of 57.10, with a native success rate of 49.44%. Recorded interactions illustrate strategy changes, selective correction, and grasp revision. These findings characterize execution-time adaptation in the evaluated system; controlled trials remain necessary to isolate the contribution of cross-episode experience.
