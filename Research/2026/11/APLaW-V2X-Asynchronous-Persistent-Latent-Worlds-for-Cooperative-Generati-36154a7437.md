---
title: "APLaW-V2X: Asynchronous Persistent Latent Worlds for Cooperative Generative Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35487"
tags: ["APLaW-V2X", "车路协同", "潜状态通信"]
---

# APLaW-V2X: Asynchronous Persistent Latent Worlds for Cooperative Generative Planning

提出基于持久共享潜世界的协同规划框架，用源时间回放吸收延迟路侧信息，仅1057字节消息达90.91 PDMS。

[阅读原文](https://arxiv.org/abs/2611.35487)

## 内容

arXiv:2611.35487v1 Announce Type: cross
Abstract: Roadside observations provide complementary information for autonomous driving, yet communication delays may cause valuable evidence to arrive after the observed scene has changed. This raises two key questions: whether delayed roadside information can still benefit current planning and how to efficiently communicate planning-relevant information under limited bandwidth. To address these challenges, we propose APLaW-V2X, a cooperative planning framework built upon a persistent shared latent world. First, we maintain recurrent world states that continuously accumulate historical observations and introduce Source-Time Replay to assimilate delayed roadside evidence at its original capture time, propagating historical corrections to the current planning state. Second, we develop Planning-Oriented Communication (POC), which extracts compact Latent State Tokens (LSTs) from persistent roadside memory to reduce communication overhead while preserving information essential for trajectory planning. The resulting world representation supports trajectory generation and is further enhanced by action-conditioned future prediction. Extensive experiments on DAIR-V2X-Seq demonstrate that APLaW-V2X achieves 90.91 PDMS and 0.83 m average L2 error with only 1,057-byte roadside messages. Comprehensive ablations further validate the effectiveness of persistent world modeling and planning-oriented latent state communication.
