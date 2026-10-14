---
title: "Many Right Answers, One Training Example: Removing Responder Noise from GRPO for LLM Recommenders"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17771"
tags: ["ReMaRk", "GRPO", "LLM推荐"]
---

# Many Right Answers, One Training Example: Removing Responder Noise from GRPO for LLM Recommenders

提出ReMaRk，将RL奖励从单个回复改为多回复联合评分，在推荐任务中降低训练成本并保持召回。

[阅读原文](https://arxiv.org/abs/2610.17771)

## 内容

arXiv:2610.17771v1 Announce Type: new
Abstract: A recommendation request on Reddit draws several replies, each naming different titles. When an LLM recommender is trained on such threads with reinforcement learning (RL), which replies should a generated list be rewarded against? The state-of-the-art recipe, Rank-GRPO, picks one reply per training example, so the advantage mostly records which reply was drawn (85% of its variance) rather than how good the list is. We argue that RL should train on the request, not on each answer, and propose ReMaRk: it scores every list once against the union of all replies' titles and samples each request equally. This makes RL cheaper. On seven backbones and three datasets, ReMaRk reaches the validation recall of 2,000 per-reply RL steps in 25 to 53% of the steps and leads at that budget; trained until neither improves, it is never significantly behind Rank-GRPO and in four of seven pairs reaches Rank-GRPO's best with fewer GPU-hours. The same reward helps on ProtoQA, where about 100 people answer each question, which points to a simple rule for RL with several valid human answers: reward them jointly.
