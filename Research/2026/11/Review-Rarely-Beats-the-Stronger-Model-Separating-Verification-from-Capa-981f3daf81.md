---
title: "Review Rarely Beats the Stronger Model: Separating Verification from Capability Transfer in LLM Pipelines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.15897"
tags: ["模型互审", "能力迁移", "锚定效应"]
---

# Review Rarely Beats the Stronger Model: Separating Verification from Capability Transfer in LLM Pipelines

在48对12个开放模型96个评审方向上，互审仅9次胜过更强模型单独作答，且成本高2.6-2.8倍。

[阅读原文](https://arxiv.org/abs/2610.15897)

## 内容

arXiv:2610.15897v3 Announce Type: replace-cross
Abstract: Qwen3-8B reviewing Llama-3.1-8B in math adds 33.2 points, yet Qwen3-8B alone is 6.4 points more accurate than the result. Reviewing another model's answer is usually judged by its gain over the generator. We show that this confuses verification, which adds accuracy beyond either model alone, with capability transfer, where a stronger reviewer supplies answers it could have given on its own. Measured against the stronger model alone, across 48 pairs of 12 open-weight models (3B to 72B) in math, knowledge, code and reasoning, review beats it in only 9 of 96 review directions, and does worse the larger the capability gap. The reason is anchoring: the reviewer mostly follows the generator, discarding its own correct answers. Review costs 2.6 to 2.8 times as much as the stronger model alone, while a selector using the same two calls is 2.7 to 4.2 points more accurate than review and cheaper. Studies of verification should report the stronger model alone, not only the gain over the generator.
