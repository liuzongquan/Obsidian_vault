---
title: "MamaReason: Unfinished Reasoning and Answer Recovery in Clinical Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18264"
tags: ["MamaReason", "临床推理", "答案续写"]
---

# MamaReason: Unfinished Reasoning and Answer Recovery in Clinical Language Models

在改编自Gemma 4 31B的MamaReason上研究未完成临床推理的答案续写，多数续写重复轨迹中已出现的诊断。

[阅读原文](https://arxiv.org/abs/2611.18264)

## 内容

arXiv:2611.18264v2 Announce Type: replace
Abstract: Answer continuation often returns a diagnosis already stated in unfinished clinical reasoning. We study this behavior in MamaReason, adapted from dense Gemma 4 31B, on MamaBench's 217 paired maternal and child-health presentations. An explicit-commitment extractor identifies a diagnosis in 75 of 94 failed RL first passes and 75 of 93 failed SFT first passes. The continuation matches that diagnosis in 67/75 RL cases and 58/75 SFT cases, using diagnosis strings alone. Reading these commitments without additional generation recovers 30 of the 40 RL pairs restored by continuation under the archived correctness labels. Recurrence controls distinguish routine mentions from repeated answer selection. An offline second-commitment trigger measures the tradeoff between earlier readout and paired accuracy. The resulting decomposition separates diagnostic content already present in a trace, completion of an accepted answer, and paired diagnostic correctness. For clinical language-model evaluation, these are distinct outcomes that become visible when the same reasoning trace is examined through multiple readouts.
