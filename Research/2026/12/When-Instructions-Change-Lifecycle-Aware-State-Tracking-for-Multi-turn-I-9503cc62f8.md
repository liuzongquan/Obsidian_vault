---
title: "When Instructions Change: Lifecycle-Aware State Tracking for Multi-turn Instruction Following"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40691"
tags: ["StateIF", "指令状态机", "多轮对话"]
---

# When Instructions Change: Lifecycle-Aware State Tracking for Multi-turn Instruction Following

提出StateIF指令生命周期状态跟踪方法，在Qwen3系列五个基准上平均提升6.4至12.7分。

[阅读原文](https://arxiv.org/abs/2611.40691)

## 内容

arXiv:2611.40691v1 Announce Type: new
Abstract: In long multi-turn interactions, instructions rarely stay fixed: users add, override and revoke constraints, declare local exceptions, make requirements conditional, and let others lapse when their scope ends. What a model should do at a given turn therefore depends on which instructions are still in force, and prior evidence suggests that models fail here mainly by losing track of that, rather than by arbitrating conflicts badly. We propose StateIF, which treats every instruction as an object with a lifecycle. Its core is the Instruction State Machine (ISM), in which a small set of discourse actions moves an instruction between six states, among them ACTIVE, SUPERSEDED and REVOKED. On this basis we (i) synthesize dialogues whose instructions keep changing with three agents, one of which maintains and re-reviews the state and labels every turn with it; (ii) cold-start the model to write the current state at the start of its reasoning; and (iii) train with rewards that score the answer against that state and the reasoning against the reference state. Across the Qwen3 series, StateIF improves over the base models on all five public benchmarks we test, by 6.4, 10.3 and 12.7 points on average at 4B, 8B and 32B, and the gains are consistently larger on the multi-turn benchmarks than on the single-turn ones.
