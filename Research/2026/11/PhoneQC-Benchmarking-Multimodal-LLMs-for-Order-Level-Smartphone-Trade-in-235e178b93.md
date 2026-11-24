---
title: "PhoneQC: Benchmarking Multimodal LLMs for Order-Level Smartphone Trade-in Inspection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28117"
tags: ["PhoneQC", "多模态LLM", "手机质检"]
---

# PhoneQC: Benchmarking Multimodal LLMs for Order-Level Smartphone Trade-in Inspection

构建335单手机回收质检基准，按表单得分评测多模态LLM，仍远低于人工。

[阅读原文](https://arxiv.org/abs/2611.28117)

## 内容

arXiv:2611.28117v1 Announce Type: new
Abstract: As vision-language models enter remote smartphone trade-in, sellers already upload six views and a diagnostic screen, which makes it easy to treat the human quote as a step a model can take over. A model may mark a crack or read the screen, yet the quote is a staff form: appearance fill stays near 0.25, and the closed models that score a little higher do so only on the orders they answer, so human appraisal remains necessary. Two obstacles stand in the way. (1) Single-view defect sets and attribute benchmarks do not score an order-level form under a fixed input contract, so a box or a leaked field can be mistaken for a finished quote. (2) The unread half of the form is the staff fields, and a model left to emit boxes or captions does not learn them. We present PhoneQC, a 335-order iPhone-heavy cut that ranks systems by a 0 to 100 form score (Score100) only inside matched protocols (images alone; images plus a detector sidecar), with a declared upper bound that is not ranked as a peer. As a case study on that board, field-only LoRA freezes the backbone, adapts attention projections, and supervises staff fields while leaving the defect list empty; the adapter sees the same images as the zero-shot model. On image-only T1 the 3B model rises from 26.6 to 33.3 at coverage 0.928; without the empty-blocker item the open ranking still favors the adapter, while the remaining gap to a person stays large on this cut.
