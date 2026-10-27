---
title: "When Does Better Acceptance Pay? A Controlled Study of Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24993"
tags: ["推测解码", "接受长度", "草稿模型"]
---

# When Does Better Acceptance Pay? A Controlled Study of Speculative Decoding

在统一训练与推理协议下重测推测解码，论文差距明显收窄，接受率收益依赖任务不确定性与服务条件。

[阅读原文](https://arxiv.org/abs/2610.24993)

## 内容

arXiv:2610.24993v3 Announce Type: replace
Abstract: The throughput gains of speculative decoding depend on the trade-off between acceptance length and execution latency. We ask when additional acceptance is worth the cost of obtaining it. We establish a comparison protocol spanning training, inference, and evaluation, remeasuring released checkpoints and retraining six drafter recipes on shared target-generated data across ten benchmarks and two target models. Alignment changes the picture: gaps that appear large in published comparisons shrink substantially under shared training and inference conditions. This narrowing motivates two deeper questions: how is acceptance improved at different costs, and when do these gains improve throughput? We find that acceptance can be improved through nearly free objective and context changes or more expensive token-to-token conditioning, which pays off most clearly under sampled drafting. DCore illustrates the former route as a strong baseline with little additional measured drafting overhead. The payoff is conditional: task uncertainty and serving conditions affect acceptance returns, execution costs, and the preferred drafter and budget. These findings inform future drafter design and deployment choices.
