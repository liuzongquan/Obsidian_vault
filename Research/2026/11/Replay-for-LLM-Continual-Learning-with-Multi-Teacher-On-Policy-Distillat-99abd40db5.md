---
title: "Replay for LLM Continual Learning with Multi-Teacher On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02746"
tags: ["MOPD", "持续学习", "回放蒸馏"]
---

# Replay for LLM Continual Learning with Multi-Teacher On-Policy Distillation

研究多教师在线蒸馏的持续学习版本，用前阶段学生作教师回放旧域提示，无需保存专家快照即可接近联合蒸馏效果。

[阅读原文](https://arxiv.org/abs/2611.02746)

## 内容

arXiv:2611.02746v2 Announce Type: replace-cross
Abstract: Multi-teacher on-policy distillation (MOPD) distills several domain experts into one student and is used in the post-training of recent large language models. It trains on all domains at once, so every expert must be available at the same time. In practice, capabilities often arrive one after another, and the experts of earlier domains may be gone when a new domain is learned. Distilling the experts in sequence then suffers from catastrophic forgetting of the earlier domains. Some recent pipelines store a snapshot after every stage and end with a multi-teacher recovery stage taught by all snapshots. The number of stored models then grows with the number of stages. Different from these pipelines, this paper formulates continual MOPD by what is kept from earlier stages and studies replay toward the previous student. Inside every stage, prompts of earlier domains are replayed with the student of the previous stage as their teacher, so neither earlier experts nor stage snapshots are kept. Two design choices of replay are explored. The replay budget of a stage is either shared among the earlier domains or fixed per earlier domain. Replay steps either distill the token distribution alone or add alignment of hidden states, region-pooled self-attention scores and value relations. A five-domain benchmark of logic, math, code, safety and instruction following is built from public experts of one 1.5B student. Experiments on its 14 benchmarks show that, without storing any snapshot, replay toward the previous student closes most of the gap between sequential distillation and joint MOPD. With a fixed replay share per earlier domain, it performs on par with recovery from all stored snapshots.
