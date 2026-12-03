---
title: "Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39847"
tags: ["自进化记忆", "失败模式", "MemPro"]
---

# Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop

分析自进化记忆系统的三类失效模式，并按问句级验证反馈使held-out准确率提升3至5点。

[阅读原文](https://arxiv.org/abs/2611.39847)

## 内容

arXiv:2611.39847v2 Announce Type: replace
Abstract: Self-evolving memory systems use large language model (LLM) agents to evaluate performance, diagnose failures, and revise shared memory components. These loops often improve early and then plateau. Their logic rests on three assumptions: evaluation identifies failures, edits repair them, and accepted repairs persist. Using question-level evidence independent of the agent, we test where each assumption fails in several self-evolution methods for memory systems on three conversational memory benchmarks and identify three failure modes. (1) Evaluation provides unstable feedback for repair. When an unchanged system is evaluated again, its set of failed questions changes, and at least half of the accepted single-step gains fall within this evaluation noise. (2) Edits break questions they do not target. Edits aimed at the stage with the most failures raise scores much more often than other edits, yet do not reduce regressions, largely because the components they change are shared across queries. (3) Across rounds, repairs do not accumulate reliably. Repairs decline toward the level of answer flips observed in an unchanged system, while regressions persist. To address these failure modes, we extend MemPro, one of the methods we study, with verified feedback, repair rounds, and paired acceptance. Each mechanism reduces the loss it targets and raises development accuracy. Held-out accuracy also improves by about 3-5 points with much lower run-to-run variation. Our results suggest that self-evolving loops should evaluate each revision more than once and track repairs and regressions at the question level.
