---
title: "Toryx Stratum: Evidence Selection for Local Multi-Document QA"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39207"
tags: ["Toryx Stratum", "多文档QA", "证据选择"]
---

# Toryx Stratum: Evidence Selection for Local Multi-Document QA

提出证据选择层STRATUM，最多十段证据在HotpotQA与MuSiQue上分别提升精确匹配6.0与9.0分。

[阅读原文](https://arxiv.org/abs/2611.39207)

## 内容

arXiv:2611.39207v1 Announce Type: new
Abstract: Multi-document question answering requires finding the relevant evidence and then using it to produce an answer. We evaluate Toryx Stratum (STRATUM), an evidence-selection layer coupled to Toryx-Glimmer, an adapted 30-billion-parameter open-weight large language model (LLM). The central question is whether a selected subset of evidence can improve answer accuracy when all required evidence is already present in the larger context.
We test this with a control that keeps the answering model and the questions fixed and changes only the evidence supplied. The control uses development questions that also informed configuration choices, so its results are not held out. Supplying only STRATUM's selected passages (up to ten of roughly 35 to 45 candidates per question) instead of the full candidate set raised exact match (EM) on all three development sets: by 6.0 points on HotpotQA, 3.0 on 2WikiMultiHopQA and 9.0 on MuSiQue. The paired 95% intervals exclude zero for HotpotQA 1.5, 11.0 and MuSiQue 3.0, 15.0 but not for 2WikiMultiHopQA -1.0, 7.5.
On 300 held-out questions per benchmark, STRATUM plus Toryx-Glimmer was competitive with five frontier cloud models on HotpotQA and 2Wiki but trailed on MuSiQue. It scored 69.0%, 86.3% and 55.0% EM, respectively, using roughly one-fifth to one-third as many answering-model input tokens as the cloud models. Coverage diagnostics identify a remaining difficulty with longer evidence chains. Answers cite passage identifiers; an exact answer that cites every gold passage is produced on 66.0%, 85.7% and 43.7% of the held-out questions.
