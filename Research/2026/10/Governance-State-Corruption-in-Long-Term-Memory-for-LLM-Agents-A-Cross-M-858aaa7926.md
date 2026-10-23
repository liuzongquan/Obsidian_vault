---
title: "Governance-State Corruption in Long-Term Memory for LLM Agents: A Cross-Model Stress Test"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30698"
tags: ["记忆治理", "长时记忆", "LLM智能体"]
---

# Governance-State Corruption in Long-Term Memory for LLM Agents: A Cross-Model Stress Test

跨六家提供商的压力测试显示，记忆治理状态损坏可使长时记忆正确率下降约40个百分点。

[阅读原文](https://arxiv.org/abs/2610.30698)

## 内容

arXiv:2610.30698v1 Announce Type: new
Abstract: An LLM agent can retrieve a memory correctly yet use it incorrectly after its validity state changes. We study governance-state corruption: faults that alter which retained records enter model-visible context while stored content and tasks remain fixed. Across six providers, 731 benchmark-grounded bases yield 2,080 matched fault pairs. In offline control-plane checks, corruption changes the operative projection in 96.25% of pairs, while oracle-backed enforcement restores it in 100%. For downstream evaluation, a deterministically selected, non-probability LongMemEval/Memora panel resolves 298 of 300 matched triplets (238 distinct bases). Clean-minus-corrupted contrasts are 40.54 percentage points in LongMemEval binary correctness (95% base-cluster interval [30.32, 50.71]) and 30.60 points in rescaled Memora FAMA ([23.31, 37.69]); both sources also show recovery. OAKS Novel native option parity holds for all 6,714 resolved outputs. Full-cohort frozen-scorer corruption/recovery effects (-27.55/+27.51 points) remain descriptive proxies, not validated native semantic population effects. These bounded findings motivate evaluating memory control-state integrity alongside retrieval accuracy.
