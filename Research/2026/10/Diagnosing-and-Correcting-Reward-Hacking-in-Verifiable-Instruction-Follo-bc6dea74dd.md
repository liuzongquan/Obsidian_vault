---
title: "Diagnosing and Correcting Reward Hacking in Verifiable Instruction Following"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19525"
tags: ["CALIF", "奖励攻击", "指令遵循"]
---

# Diagnosing and Correcting Reward Hacking in Verifiable Instruction Following

揭示可验证指令遵循评测的奖励攻击盲区，提出轻量方法CALIF加入校准似然奖励，在IFBench提升约束满足同时保持回答质量。

[阅读原文](https://arxiv.org/abs/2610.19525)

## 内容

arXiv:2610.19525v1 Announce Type: cross
Abstract: Verifiable instruction-following benchmarks emphasize output-constraint satisfaction but can overlook whether responses meaningfully answer the underlying request, creating an evaluation blind spot. We show that frontier models can receive full credit for responses with little substantive answer content. Using the same verifier-based criterion as a training reward can induce reward hacking, as publicly released checkpoints exhibit higher constraint satisfaction but lower response quality after reinforcement learning with verifiable rewards. To address this reward hacking, we introduce CALIF, a lightweight method that augments verifier rewards with a calibrated likelihood-based bonus to preserve response quality. CALIF evaluates response likelihood under the request alone using the existing frozen reference policy, requiring no additional judge or learned reward model. Across models ranging from 1.7B to 8B in reasoning and non-reasoning modes, CALIF improves constraint satisfaction on IFBench while maintaining response quality near or above pre-RL levels. It also outperforms corresponding base policies in 40 of 45 model-metric comparisons across three rubric-based instruction-following benchmarks, demonstrating gains beyond training verifiers.
