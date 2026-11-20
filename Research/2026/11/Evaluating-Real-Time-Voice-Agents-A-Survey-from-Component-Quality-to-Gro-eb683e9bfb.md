---
title: "Evaluating Real-Time Voice Agents: A Survey from Component Quality to Grounded Outcomes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.30798"
tags: ["语音Agent", "评测综述", "TRG标准"]
---

# Evaluating Real-Time Voice Agents: A Survey from Component Quality to Grounded Outcomes

综述136篇实时语音Agent评测研究，指出外部状态验证缺失并提出TRG最低报告标准。

[阅读原文](https://arxiv.org/abs/2609.30798)

## 内容

arXiv:2609.30798v2 Announce Type: replace
Abstract: Real-time voice agents must decide when to speak, recover from disruption, and act only when the conversation requires it. But currently their evaluation is fragmented and is split across speech quality, turn-taking, tool calling, and task completion. We review 136 primary works published up to October 2, 2026, and code each on two axes: the capability an evaluation exercises, namely timing, recovery, grounded outcome, and, where relevant, multiparty conduct; and the strength of its evidence, namely evaluation conditions and grading instrument. The coding locates the gaps. Only 13 of 91 evaluation works check external state or action traces, only 5 of 21 grounded-outcome benchmarks use real human speech, and only 2 of 26 multiparty benchmarks verify state. Three claims follow. Architecture constrains deployment but does not determine results. It has been observed that benchmarks can verify outcomes, but few do. Evaluating an agent solely through one-on-one user interaction leaves critical gaps: it cannot confirm if the agent is speaking to the correct person, verify that person's authority, or identify the proper moments for strategic silence. From the taxonomy we derive TRG, short for Timing-Recovery-Grounded, a minimum reporting standard, and apply it to three published reports with different architectures. In one, tool-selection F1 is 82.5% while exact-call success is 33.0%, with no evidence of external task state. None of the three reports measures task state after an interruption. TRG governs what is reported and assigns no composite score. Per-source codes and tooling accompany the submission.
