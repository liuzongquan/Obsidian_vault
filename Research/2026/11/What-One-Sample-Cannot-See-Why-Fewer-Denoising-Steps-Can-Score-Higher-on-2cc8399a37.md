---
title: "What One Sample Cannot See: Why Fewer Denoising Steps Can Score Higher on Physics Benchmarks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25632"
tags: ["Kernel Physics-IQ", "世界模型评测", "采样步数"]
---

# What One Sample Cannot See: Why Fewer Denoising Steps Can Score Higher on Physics Benchmarks

指出Physics-IQ单样本评分会奖励退化预测，提出Kernel Physics-IQ指标并揭示少步采样得高分假象。

[阅读原文](https://arxiv.org/abs/2611.25632)

## 内容

arXiv:2611.25632v1 Announce Type: new
Abstract: When a storm can head north or south, a forecast down the middle may score better under squared error than either plausible path. The same paradox appears when video generators are tested as world models: fewer denoising steps can raise physics scores even as videos blur or stop moving early. Why? Physics-IQ compares each generated video with one recording, although a scene can have multiple valid futures. An exact decomposition shows its scores can reward reduced variation among generated futures, even when their distribution becomes less accurate. We introduce Kernel Physics-IQ to remove this incentive in expectation, needing only two independent samples per condition. Two-step sampling lowers Kernel Physics-IQ in all five image-to-video models. For CogVideoX, the official score rises by 0.055 while ours falls by 0.131. Changing the sampling schedule reveals further differences official scores miss. In controlled physical systems with known outcome probabilities, our metric favors the true distribution over collapsed predictions. In short, a world model should be judged not only by how closely one video matches what happened, but by how faithfully its predictions represent what could have happened.
