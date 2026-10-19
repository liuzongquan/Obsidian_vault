---
title: "A Plausible Explanation Is Enough to Mislead Multimodal Judges"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22631"
tags: ["多模态裁判", "合理性捕获", "VQA"]
---

# A Plausible Explanation Is Enough to Mislead Multimodal Judges

论文提出JUPE基准，发现合理解释使14个多模态裁判降低拒绝错误答案12.7-13.8个百分点。

[阅读原文](https://arxiv.org/abs/2610.22631)

## 内容

arXiv:2610.22631v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) increasingly serve as judges in training and evaluation pipelines, often assessing answers together with explanations. Although AI judges are sensitive to textual factors, it remains unclear whether ordinary plausible explanations can sway judgments requiring visual verification. We introduce JUPE, a visual-question-answering (VQA)-style benchmark that fixes answers while varying explanations.
Across 14 MLLM judges, ordinary explanations that sound plausible mislead judges, with effects comparable on average to deliberately persuasive arguments. Plain justifications and chain-of-thought rationales reduce rejection of incorrect answers by 12.7 and 13.8 percentage points, respectively. We call this failure plausibility capture. Using signal detection theory, we find a significant mean shift in decision criterion toward acceptance, without a clear change in mean discriminability. Explanations sway judgments across domains, explanation generators, and judging protocols, while tested mitigations offer limited, model-dependent protection. Such shifts can inflate performance estimates when judges evaluate answers with explanations.
