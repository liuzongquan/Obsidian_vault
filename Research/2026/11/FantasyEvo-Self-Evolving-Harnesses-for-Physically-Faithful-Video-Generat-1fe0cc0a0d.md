---
title: "FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37090"
tags: ["FantasyEvo", "视频生成", "物理一致性"]
---

# FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation

FantasyEvo通过自进化学习模型特定的提示书写策略，在三款视频扩散模型上物理一致性优于原始提示8.5至24.7分。

[阅读原文](https://arxiv.org/abs/2611.37090)

## 内容

arXiv:2611.37090v1 Announce Type: cross
Abstract: Video diffusion models (VDMs) generate visually convincing footage but routinely violate physical laws. Pairing them with reasoning agents that rewrite the prompt seems a natural fix, but existing physics-aware agents gain little: across three VDMs and two benchmarks, the best of them exceeds a hand-written rewriting template by at most 4.6 points and falls below it in three of six settings. We argue that what is missing is not more test-time reasoning but better communication with the VDM: the same agent produces markedly different videos depending on how it writes the prompt, and what works for one VDM need not work for another. Therefore, we propose FantasyEvo, which learns a model-specific communication policy through iterative self-improvement: a judge agent scores generated videos against physical criteria, an evolution agent revises the policy based on which criteria failed and how the prompt conveyed them, and only revisions that improve held-out performance are kept. At test time, the frozen policy adds a single prompt-writing step per task, with one VDM call and no feedback loop. On Physics-IQ and StEvo across three VDMs, FantasyEvo outperforms raw prompting by 8.5 and 24.7 points on average, surpassing prior agent-based methods by 3.4 and 13.3 points.
