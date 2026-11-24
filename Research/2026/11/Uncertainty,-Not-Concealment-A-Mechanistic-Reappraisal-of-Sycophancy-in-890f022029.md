---
title: "Uncertainty, Not Concealment: A Mechanistic Reappraisal of Sycophancy in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10297"
tags: ["VLM谄媚", "不确定性", "胸片RAG"]
---

# Uncertainty, Not Concealment: A Mechanistic Reappraisal of Sycophancy in Vision-Language Models

通过表征探测、激活引导与二选一诊断，发现VLM对矛盾胸片报告是门控不确定性而非刻意隐瞒。

[阅读原文](https://arxiv.org/abs/2611.10297)

## 内容

arXiv:2611.10297v2 Announce Type: replace
Abstract: Vision-language models (VLMs) in medical retrieval-augmented generation must be able to say when a retrieved report contradicts the X-ray, so understanding whether they can detect such conflicts is important for safe deployment. The sycophancy mask hypothesis holds that these models internally detect conflicts but refuse to report them, concealing a detected contradiction. We introduce a three-part diagnostic that separates concealment from uncertainty: representation probing, activation steering, and two-way forced choice. Across four instruction-tuned VLMs on chest X-rays, we confirm behavioral suppression of contradiction and find that a linear probe separates matched from mismatched inputs, beyond what a simple CLIP model achieves. Steering the learned conflict direction never elicits contradiction, and forcing a binary choice does not recover one; instead, cross-modal attention to the image drops on mismatched pairs. We conclude that these models fail to contradict because the mismatch registers as hedged, gated uncertainty rather than concealed knowledge, calling for re-grounding and uncertainty surfacing. Code is available at https://github.com/mohamed-eldagla/Uncertainty-Not-Concealment/.
