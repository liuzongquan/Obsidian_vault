---
title: "X-Fly: Learning to Reach and Stop in Full-Chunk Aerial Vision-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21450"
tags: ["X-Fly", "空中导航", "视觉语言导航"]
---

# X-Fly: Learning to Reach and Stop in Full-Chunk Aerial Vision-Language Navigation

提出分阶段训练的X-Fly实现全块空中视觉语言导航，test-seen成功率74.18%远超全块行为克隆的16.45%。

[阅读原文](https://arxiv.org/abs/2610.21450)

## 内容

arXiv:2610.21450v1 Announce Type: cross
Abstract: Aerial vision-language navigation (VLN) agents built on large vision-language models are expensive to query. Executing a complete predicted action chunk before replanning amortizes this cost, reducing model inference from 195 to 42 ms per executed waypoint for our policy. It also moves the states at which the policy is queried away from expert demonstrations, which supervise neither recovery from these states nor termination at the learner's own arrival. On OpenFly test-seen, no-stop failures account for 47.78% of full-chunk behavior cloning (BC) outcomes. We present X-Fly, a staged training framework for full-chunk aerial VLN. Recovery DAgger labels learner-visited decision states with smooth chunks that reconnect to future expert segments and with STOP at the first in-region state. Flow-GRPO then jointly refines the chunked flow controller and a Bernoulli STOP policy from same-task closed-loop outcomes, supplemented by outcome-verified stopping supervision. With eight controls per decision, X-Fly reaches 74.18% SR on test-seen and 51.73% on test-unseen, compared with 16.45% and 18.43% for full-chunk BC and 32.04% and 29.46% for DreamFly.
