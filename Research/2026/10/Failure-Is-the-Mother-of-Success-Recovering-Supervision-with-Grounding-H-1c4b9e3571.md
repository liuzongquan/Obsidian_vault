---
title: "Failure Is the Mother of Success: Recovering Supervision with Grounding Hindsight"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21018"
tags: ["RSHD", "GRPO", "失败回放"]
---

# Failure Is the Mother of Success: Recovering Supervision with Grounding Hindsight

提出回放选择式事后蒸馏RSHD，将全失败的GRPO样本经纠错笔记重解验证后转为监督，跨模型与领域稳定提升。

[阅读原文](https://arxiv.org/abs/2610.21018)

## 内容

arXiv:2610.21018v1 Announce Type: new
Abstract: When every rollout for a problem fails, GRPO receives neither a successful exemplar nor a nonzero group-relative advantage, so it learns nothing from exactly the problems it most needs to learn. The failed reasoning can nevertheless suggest what to try next. We present Replay-Selected Hindsight Distillation (RSHD), which turns failed attempts into an additional, tested source of supervision during GRPO training. The policy writes a corrective note about each failed attempt without seeing a reference answer or solution, then re-solves the problem with the note in context. A note is admitted only if its replays succeed more often than the original group did, after screening for notes that state the answer, and an admitted replay is distilled into the plain-prompt policy. Because admission is decided by fresh successes rather than by the failed rollout itself, the procedure can recover supervision from groups in which every attempt failed, and it applies equally to failures in mixed groups. Only the policy is trained, the only judge is the outcome verifier, and deployment requires no notes or extra inference. Across model families and sizes and two training domains, RSHD consistently improves over GRPO on in-domain benchmarks, and the gains carry over to out-of-domain evaluation sets.
