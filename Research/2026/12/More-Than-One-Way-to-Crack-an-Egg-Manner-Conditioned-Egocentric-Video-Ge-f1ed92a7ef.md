---
title: "More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05906"
tags: ["Manner inversion", "第一视角视频", "动作风格"]
---

# More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions

提出方式条件视频生成与manner inversion，从参考视频学习文本token控制日常动作执行方式。

[阅读原文](https://arxiv.org/abs/2612.05906)

## 内容

arXiv:2612.05906v1 Announce Type: new
Abstract: Two people rarely perform the same action the same way. One may use a different grasp, hand, tool, or speed, yet reach the same outcome. We call these different ways of performing an action 'manners'. In contrast, current video generators often default to a single common manner when generating daily actions. We introduce manner-conditioned generation, the task of envisaging an action in a desired manner within a given scene. As manners are often hard to describe but easy to demonstrate, we specify each with a few reference videos showing it. To obtain these examples, we automatically discover manners in unscripted egocentric videos, where people act as they habitually would, yielding 610 manners across 50 everyday actions in the HD-EPIC dataset. To control the manner at generation time, we propose manner inversion, which learns a few text-space token embeddings from the reference videos on a frozen video generator. We find that manner is set in the earliest denoising steps, so we learn and apply these manner tokens at high noise levels. We also introduce a tractable benchmark of three contrasting manners per action, over 10 actions. We compute manner accuracy using an MLLM judge that matches each generated video to its manner and vice versa. Our method achieves a manner accuracy of 0.56, surpassing motion transfer (0.44) and text prompting (0.38) baselines, while preserving scene consistency and realism.
