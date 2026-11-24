---
title: "FAER: A Negative-Result Audit of Offline Trajectory Replay Selection on GSM8K"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.00385"
tags: ["FAER", "GSM8K", "负结果审计"]
---

# FAER: A Negative-Result Audit of Offline Trajectory Replay Selection on GSM8K

审计GSM8K离线轨迹回放SFT，三种选择规则均不如不更新基线，仅解析器修复带来增益。

[阅读原文](https://arxiv.org/abs/2610.00385)

## 内容

arXiv:2610.00385v3 Announce Type: replace-cross
Abstract: Offline trajectory replay selects model-generated reasoning traces from a frozen cache for supervised fine-tuning (SFT), yet cache-side answer correctness need not predict downstream accuracy on unseen problems. We report a failure-retaining audit of offline response SFT on GSM8K with Qwen3-1.7B fp16 LoRA over a frozen 384-row cache (256 training rows and 128 excluded held-out rows). Across three seeds (13, 17, 23) on a 256-problem test split, all three 32-row replay rules (uniform, format-feedback, and feedback-aware) obtain mean strict accuracies (0.7786, 0.7682, and 0.7956) below the no-update base model (0.8008), and every paired 95% confidence interval spans zero. Selector ranking is post-hoc unidentified (3 completed selectors versus the repaired protocol's minimum of 5, with rank correlation spanning both signs). Under an 8,192-supervised-token windowed schedule, 9 of 12 runs halt under calibration drift or unresolved nonfinite training loss or gradients, leaving only full-cache replay completed at 0.7721. A repaired campaign with dynamic loss scaling halted at its learning-rate pilot under reference-solution loss drift before accessing the 346-problem locked test split. Because the gold-rationale positive control was never executed, these negative results cannot separate cache quality, selector quality, and learner-protocol limits. Our one positive finding separates parser repair from prompt changes on a 64-problem audit split: reparsing fixed base generations with a Decimal extractor raises parse rate from 0.8750 to 1.0000 and accuracy from 0.7344 to 0.8281, whereas appending a format suffix flips 0.2500 of canonical answers. A preregistered replication on 512 fresh GSM8K training problems reproduces this parser-only gain (+8.40 pp, 95% CI [+6.05, +10.94]) for this checkpoint. We contribute a ledger-traceable negative-result record and 9 lessons learned.
