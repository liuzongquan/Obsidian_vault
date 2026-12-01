---
title: "EviBench: Multi-Modal Product Understanding under Missing and Conflicting Evidence"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39498"
tags: ["EviBench", "多模态商品问答", "弃答"]
---

# EviBench: Multi-Modal Product Understanding under Missing and Conflicting Evidence

发布EviBench联合评测商品问答的作答、证据理解与弃答，最高选项准确率86.83%但证据状态识别仅38.50%。

[阅读原文](https://arxiv.org/abs/2611.39498)

## 内容

arXiv:2611.39498v1 Announce Type: new
Abstract: E-commerce livestreams present product information through images, video, speech, and text, but these sources may be incomplete or inconsistent. Reliable multimodal product question answering requires assessing whether the available evidence supports an answer: a missing source does not necessarily make a question unanswerable, whereas insufficient evidence or an unresolved, relevant conflict calls for abstention. We introduce EviBench, a benchmark comprising 3,182 examples across five e-commerce question-answering tasks that jointly evaluates answering ability, evidence understanding, and abstention decisions. Evaluations of four open-source and six proprietary models show that selecting the correct answer does not imply accurately understanding the underlying evidence conditions: the model achieving the highest option accuracy of 86.83\% correctly identifies the evidence state on only 38.50\% of examples. To address this gap, we propose Evidence Intervention Group Relative Policy Optimization (EI-GRPO). Starting from supervised fine-tuning, EI-GRPO trains on paired inputs that share a question but differ in evidence conditions. It combines individual-response rewards, cross-condition field-correctness rewards, and separately computed advantages for each endpoint to coordinate answer selection with evidence assessment. Across four backbone models, EI-GRPO yields broader improvements in answer selection, evidence understanding, and appropriate abstention over supervised fine-tuning, reducing structured hallucinations without increasing over-refusal. These results demonstrate that EviBench reveals deficiencies in evidence assessment beyond answer correctness, while EI-GRPO helps models make more reliable answering decisions under missing and conflicting multimodal inputs.
