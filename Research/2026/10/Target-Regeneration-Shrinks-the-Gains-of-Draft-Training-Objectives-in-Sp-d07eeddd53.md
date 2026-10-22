---
title: "Target Regeneration Shrinks the Gains of Draft-Training Objectives in Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29013"
tags: ["推测解码", "草稿训练", "目标重生成"]
---

# Target Regeneration Shrinks the Gains of Draft-Training Objectives in Speculative Decoding

研究推测解码中草稿训练目标收益，发现目标模型重写语料后蒸馏和门控增益明显缩小。

[阅读原文](https://arxiv.org/abs/2610.29013)

## 内容

arXiv:2610.29013v1 Announce Type: new
Abstract: Speculative decoding accelerates large language models by verifying drafted tokens in parallel. New draft-training objectives are usually credited with the acceptance they add over cross-entropy on externally written responses, yet many pipelines let the target rewrite them. We ask how much of that gain survives. With a vision-language target and a block drafter, we train three objectives on four versions of one corpus: cross-entropy on corpus tokens, token-level distillation from the target, and distillation gated to positions that would survive verification. Distillation and the gate add large gains on external responses, but after greedy regeneration, distillation adds a smaller gain and the gate little or none. The shrinkage persists across data orders, position weights, verifiers, decoding temperatures and, for distillation, initializations and learning rates. Most of it remains at matched supervised length and at each objective's best measured training length. A second vision corpus shows the shrinkage, as does a text-only replication, for distillation also with an autoregressive drafter. Objective gains should therefore be measured against a target-regenerated baseline and across training lengths. Our code is available at https://github.com/js-lee-AI/TargetRegeneration.
