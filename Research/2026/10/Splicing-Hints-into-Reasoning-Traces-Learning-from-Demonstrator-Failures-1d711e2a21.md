---
title: "Splicing Hints into Reasoning Traces: Learning from Demonstrator Failures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13996"
tags: ["推理轨迹", "示范失败", "数学证明"]
---

# Splicing Hints into Reasoning Traces: Learning from Demonstrator Failures

提出SPLICE离线数据生成流程，按参考解答验证进度、截断失败轨迹并拼接渐进提示，所得模型在AIME与奥赛证明上优于未编辑轨迹蒸馏。

[阅读原文](https://arxiv.org/abs/2610.13996)

## 内容

arXiv:2610.13996v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards improves mathematical reasoning when a final answer can be checked, but a correct answer does not certify the derivation behind it, and proof problems offer no answer to check. Replacing the check with a reasoning model as an in-loop verifier faces a fundamental obstacle: the policy must already produce occasional correct attempts for any reward to exist, which it may never do at olympiad level. We instead move verification and repair out of the training loop and into offline data generation with SPLICE, a workflow in which a second model, given only a reference solution, edits a reasoning model's traces as they are generated: it verifies progress, truncates a failed trace at its last verified step, and splices in an adaptively strengthened hint until progress resumes. The resulting dataset includes repaired examples whose sampled unaided trajectory failed, with failed continuations removed and progress repeatedly checked against the reference solution. A model finetuned on SPLICE traces outperforms the same model distilled from the reasoning model's unedited traces on AIME and, under a grading protocol validated against human grades, on olympiad proofs. The trained model's own traces show a corresponding behavioral signature: at difficult points it announces a branch in the style of the spliced hints and takes riskier steps, with predictive entropy rising there and just after, a pattern absent from the model trained on unedited traces.
