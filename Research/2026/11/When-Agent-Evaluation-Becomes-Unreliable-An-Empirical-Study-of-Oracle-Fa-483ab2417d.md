---
title: "When Agent Evaluation Becomes Unreliable: An Empirical Study of Oracle Failures and Configuration-Dependent Measurement in an LLM Agent Benchmark"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.16067"
tags: ["Agent评测", "Oracle缺陷", "奖励时序污染"]
---

# When Agent Evaluation Becomes Unreliable: An Empirical Study of Oracle Failures and Configuration-Dependent Measurement in an LLM Agent Benchmark

审计LLM Agent评测框架的Oracle缺陷，量化奖励时刻状态污染使成功率从94.3%降至65.5%，并提出状态完整性不变量与对照。

[阅读原文](https://arxiv.org/abs/2610.16067)

## 内容

arXiv:2610.16067v3 Announce Type: replace-cross
Abstract: Agent evaluation harnesses are software that run tests, generate inputs and decide outcomes with a test oracle. We audit defects a score table cannot show.
First, a systematic oracle-integrity auditing approach - five state-integrity invariants and three controls - injects seven defect classes across three targets. It detects 54/57 separable target-variant combinations and 56/63 overall; the sole cross-target miss is G5b\_exception\_swallow, and the un-injected implementation raises no alarm. Against a basic-check suite built from its own components, the full suite adds 20 detections (exception restoration, order dependence, format tolerance) at 1.7-1.8x the check cost; no check detects over-lenient numeric matching. Upstream reports (tau-bench PR #89, issue #92) identify reward-induced state contamination; we quantify its consequence when a harness scores after the session. A reward-time reset leaves the reference state in place: database passes fall from 4,194 to 2,883 over 4,320 episodes, and success from 94.3% to 65.5%. The non-uniform correction removes 24 to 34 points per agent and changes the highest point estimate.
Second, a 3,240-episode ablation links localisation of three documents to lower collapse in the tested configuration, without ordering them; a second domain reverses the language effect.
Third, the method did not transfer to an independent benchmark; we name the required contract. A replication package recomputes every reported statistic offline except the AppWorld probes, with no model calls.
