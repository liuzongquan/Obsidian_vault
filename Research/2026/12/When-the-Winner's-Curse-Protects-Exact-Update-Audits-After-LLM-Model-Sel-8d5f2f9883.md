---
title: "When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41071"
tags: ["更新审计", "模型选择", "HybridCertified"]
---

# When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection

提出HybridCertified利用赢家诅咒偏差进行LLM更新认证，减少虚假升级并节省评估预算。

[阅读原文](https://arxiv.org/abs/2611.41071)

## 内容

arXiv:2611.41071v1 Announce Type: new
Abstract: Modern large language model (LLM) production relies on continual checkpointing and model selection across fine-tuning runs, prompts, and adaptation recipes. Because decoding and verification are costly, selection typically rests on a single pass over a finite validation panel. Under the classical winner's curse, picking the top scorer without adjustment incurs upward bias from favorable random error realizations. Standard practice therefore discards these cached scores when auditing a follow-up update, forfeiting up to half the paired sample under a fixed evaluation budget. We invert this bias into a provable safeguard for upgrade certification: because parent optimism enters the child-minus-parent gain negatively, panel reuse suppresses false upgrades while supplying up to twice as many pairs. Building on this asymmetry, HybridCertified pairs an exact one-sided McNemar gate that guarantees conditional finite-sample false-upgrade control under arbitrary within-item candidate correlation with deterministic completion certificates for zero-distortion early stopping. Across 224 LLM cohorts spanning Qwen3-8B and Mistral-7B, HybridCertified reliably blocks forgetting and overfitting regressions while preserving beneficial updates, eliminates normal-test Type-I inflation, improves accuracy over a calibrated fresh audit on power-limited updates, and saves up to twice as many virtual queries, skipping over 70% of the budget on degrading updates.
