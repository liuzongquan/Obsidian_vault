---
title: "Tractus: Fast Dual-Mode Decision Foundation Models with Temperature-Guided Deliberation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40633"
tags: ["Tractus", "双模式决策", "自适应推理"]
---

# Tractus: Fast Dual-Mode Decision Foundation Models with Temperature-Guided Deliberation

提出Tractus双模式决策模型族，按需推理并减少38.1%token，4B准确率提至88.31%。

[阅读原文](https://arxiv.org/abs/2611.40633)

## 内容

arXiv:2611.40633v1 Announce Type: new
Abstract: Autoregressive decoding incurs sequential latency and token overhead in time-critical decisions, and free-form text lacks calibrated action probabilities. Prior approaches face distinct tradeoffs: single-pass scorers run at fixed depth, disjoint cascades drop KV prefixes across models, and unconditional chain-of-thought decodes traces on routine queries. We introduce Tractus, a 0.8B-9B dual-mode family on Qwen3.5 sharing one checkpoint per scale: Tractus-decision scores candidates in one prefill pass without decoding via a 99.9% smaller readout, while Tractus continues over the same KV prefix into reasoning when needed. Mode selection uses Thermostasis, an analytic mechanism with five constants and zero fitted temperatures combining bounded logit softcapping, shift-invariant centering, an analytic temperature schedule, joint confidence-margin routing, a safety ratchet, and two optional Decision Index 0.3 priors. Within our family under greedy decoding, adaptive deliberation emerges at 4B with Stage-3 RLVR and 32-layer depth: on 8K JevBench-231, Tractus raises 4B accuracy from 76.19% to 88.31% with fewer tokens than unconstrained reasoning and reaches 90.91% at 9B, 3.46 pp below unconstrained reasoning, exiting single-pass on most queries while cutting tokens by 38.1%. Out of distribution at 4B-9B, unit-temperature softcapping yields the lowest tested single-pass wECE, whereas the 2D thermostat raises OOD wECE and serves for triage while cutting 0.8B Stage-1 ID ECE by 58.5%. Tractus-decision leads Decision Index 0.3 Balanced Skill across all four tiers using two 9B priors while trailing Balanced Raw. On the 831-task exploratory suite comparing 3-prompt Tractus to 1-prompt baselines, Tractus-9B resolves over half of queries without decoding at lower latency than Qwen3.5-9B Thinking with zero logit-recovery failures, while Gap-Only routing reaches 92.2% on JevBench-231.
