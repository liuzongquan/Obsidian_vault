---
title: "Test-Time Compute Scales Better with Parallel Agent Teams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09798"
tags: ["并行智能体团队", "测试时扩展", "长时任务"]
---

# Test-Time Compute Scales Better with Parallel Agent Teams

提出并行智能体团队方法，27B模型与100智能体预算下在12项长时任务中10项优于并行采样。

[阅读原文](https://arxiv.org/abs/2611.09798)

## 内容

arXiv:2611.09798v1 Announce Type: new
Abstract: Test-time scaling improves the performance of a fixed model by spending more computation at inference. There are two common ways to spend it on agents when a verifier can score every attempt. Best-of-N sampling runs many independent agents and keeps the best result but saturates quickly. One large team of collaborating agents can score higher but stops improving as it grows. Can we get the best of both? Our method, parallel agent teams, does so by sampling many small teams in parallel and keeping the best team's result. We test it on 12 long-horizon tasks from GPU kernels and formal proofs to exploit development. With a 27B model and a budget of 100 agents, parallel teams of ten beat parallel agents on 10 of 12 tasks and beat one team of 100 on all four tasks where we ran such large teams. At equal dollar cost the same parallel teams beat a frontier model on half the tasks. A simple statistical model shows that individual agents lose because their many samples have a low mean and that one large team loses because a single sample gets no gain from variance. Sampling many small teams in parallel balances a high mean with the gain from variance. Parallel agent teams thus offer a more effective way to scale test-time compute.
