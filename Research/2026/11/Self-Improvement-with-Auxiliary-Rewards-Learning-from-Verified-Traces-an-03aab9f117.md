---
title: "Self-Improvement with Auxiliary Rewards: Learning from Verified Traces and Evaluating Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41296"
tags: ["辅助奖励", "自改进", "痕迹偏好"]
---

# Self-Improvement with Auxiliary Rewards: Learning from Verified Traces and Evaluating Transfer

比较置信度与熵两类辅助奖励用于小模型自改进，UID-Conj.在线宏平均比TTRL提升2.08个百分点。

[阅读原文](https://arxiv.org/abs/2610.41296)

## 内容

arXiv:2610.41296v1 Announce Type: new
Abstract: Answer-level rewards cannot distinguish reasoning traces with equally correct outcomes. We study whether auxiliary trajectory preferences improve small-language-model self-improvement and transfer under limited supervision. We compare confidence-based (SC) and entropy-based metrics (UID-Conj.), which combines global entropy variation and local smoothness, through online reward augmentation and offline training on correct responses. Online experiments adapt Qwen3-1.7B on 30 AIME problems without reference answers; offline experiments use historical AIME problems. UID-Conj. improves the online macro-average across the adaptation benchmark and three transfer benchmarks by 2.08 percentage points over unmodified TTRL. The strongest evidence comes from offline weighted SFT: UID-Conj. exceeds uniform weighting on the same response pool by 1.93 points, with a paired prompt-bootstrap 95\% CI of [0.44, 3.44]. Benefits are task-dependent: SC rewards judged trace quality and instruction following, while UID-Conj. rewards yield stronger training outcomes in several settings. We find that auxiliary preferences can expose learning value among equally correct traces not captured during inference time, motivating their evaluation through downstream gains.
