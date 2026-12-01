---
title: "SLAI T-Rex-V2: Full-Stack Post-Training, RL Infrastructure, and Agentic Modeling for Operations Research on Ascend SuperPOD"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38571"
tags: ["T-Rex-V2", "运筹建模", "昇腾"]
---

# SLAI T-Rex-V2: Full-Stack Post-Training, RL Infrastructure, and Agentic Modeling for Operations Research on Ascend SuperPOD

基于DeepSeek-V4-Flash在昇腾SuperPOD后训练运筹建模系统，单轮准确率38.26%升至50.86%并接入求解器智能体。

[阅读原文](https://arxiv.org/abs/2611.38571)

## 内容

arXiv:2611.38571v1 Announce Type: cross
Abstract: Solving practical operations research (OR) problems requires translating ambiguous natural-language descriptions into exact mathematical formulations and executable solver code. We present SLAI T-Rex-V2, an OR modeling system built on DeepSeek-V4-Flash and Huawei Ascend SuperPOD. Guided by failure modes surfaced through repeated base-model sampling, we construct a solver-verified data synthesis pipeline and post-train SLAI T-Rex-V2 via cold-start SFT and multi-stage reinforcement learning. On our expert-curated SLAI-OR-Bench and SLAI-OR-Bench-Hard benchmarks, single-turn accuracy improves from 38.26% to 50.86% (+5.82 and +6.59 points over GPT-6.1-Sol and Claude Opus 5.5) and from 26.88% to 35.89%, slightly surpassing single-draw frontier baselines. Beyond single-turn generation, pairing the base model with a lightweight solver-in-the-loop agent harness lifts SLAI-OR-Bench-Hard accuracy to 40.86%, reaching 49.46% with reusable general OR skills and 55.48% with benchmark-tailored priors. To sustain efficient and stable MoE reinforcement learning on Ascend, we further prevent training-inference numerical drift from triggering RL collapse, cut rollout token generation by 82.5% through calibrated trajectory reuse, accelerate low-concurrency OR serving with native multi-token prediction, and scale agentic RL for NPU kernel optimization.
