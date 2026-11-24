---
title: "ComplexIF: A Challenging Multi-Turn, Multi-Constraint Instruction-Following Benchmark"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29775"
tags: ["ComplexIF", "多轮指令", "约束遵循"]
---

# ComplexIF: A Challenging Multi-Turn, Multi-Constraint Instruction-Following Benchmark

发布多轮多约束指令遵循基准ComplexIF，最强模型可验证任务全满足者不足一半。

[阅读原文](https://arxiv.org/abs/2611.29775)

## 内容

arXiv:2611.29775v1 Announce Type: new
Abstract: As frontier LLMs saturate existing instruction-following benchmarks, measuring further progress requires harder tests that remain faithful to real use. In practice, users often combine several constraints, add them at different turns of a conversation, and expect all of them to hold in the assistant's response. We introduce ComplexIF, a challenging benchmark for this setting, together with the automatic pipeline that generates it. The pipeline expands seed requests into multi-turn conversations, weaves constraints into their turns, and keeps only tasks that a strong model can solve, so difficulty can be raised by adding constraints or turns while every task stays solvable. ComplexIF's two splits test complementary sides of instruction following: a verifiable split of format constraints, checked by programs, and a rubric split of semantic instructions, such as a tone or an audience, checked with an LLM judge. Across 14 proprietary and open-weight models, even the strongest satisfies every constraint on fewer than half of the verifiable tasks, and no model leads on both splits.
