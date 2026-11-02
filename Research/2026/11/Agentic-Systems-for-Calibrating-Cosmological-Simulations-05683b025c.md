---
title: "Agentic Systems for Calibrating Cosmological Simulations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40685"
tags: ["AgenticTuner", "宇宙学标定", "LLM优化器"]
---

# Agentic Systems for Calibrating Cosmological Simulations

提出AgenticTuner智能体标定流程，让LLM作为优化器提出参数试验，以更低CPU成本达到竞争性标定效果。

[阅读原文](https://arxiv.org/abs/2610.40685)

## 内容

arXiv:2610.40685v1 Announce Type: cross
Abstract: Calibrating a cosmological simulation is an expensive, high-dimensional parameter optimization task. Previous works employ Bayesian optimization for automation, which treats the simulator as a black box and precludes the incorporation of human domain knowledge or workflow into the selection policy. We propose AgenticTuner, an agentic calibration pipeline with a present-day large language model serving as the optimizer who proposes the next parameter trial. We show that these agents can achieve competitive calibration performance at a fraction of the CPU cost when they are given informal, human-readable priors (such as codebase, documentation, and heuristic guides that seasoned scientists may possess). We hope this work serves as an early step toward AI scientists that can carry out complex, long-horizon scientific tasks.
