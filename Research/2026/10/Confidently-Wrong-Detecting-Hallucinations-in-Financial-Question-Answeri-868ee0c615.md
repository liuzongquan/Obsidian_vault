---
title: "Confidently Wrong: Detecting Hallucinations in Financial Question Answering from LLM Internal States"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.11414"
tags: ["自信幻觉", "金融问答", "线性探针"]
---

# Confidently Wrong: Detecting Hallucinations in Financial Question Answering from LLM Internal States

在FinQA与TAT-QA上训练残差流线性探针检测自信幻觉，AUROC达0.68-0.77优于输出级基线，而八个重采样全一致的自信答案仍有15-23%错误。

[阅读原文](https://arxiv.org/abs/2607.11414)

## 内容

arXiv:2607.11414v2 Announce Type: replace
Abstract: Large language models (LLMs) in financial applications fail most consequentially when they are confidently wrong. Hedged, uncertain answers invite scrutiny, whereas confident errors silently degrade downstream decisions without warning. We ask how reliably such confidently wrong answers, or confident hallucinations, can be detected from a model's internal activations, and whether those activations carry information beyond its output-level confidence signals. We train linear probes on the residual stream and evaluate them on two established numerical question-answering (QA) benchmarks built from real filings, FinQA and TAT-QA. Behavioral confidence is measured as the agreement among eight resampled answers to the same question, and probe effectiveness is compared against baselines, such as token log-probabilities and the model's own True/False self-assessment of its answer. Our findings show that among confident answers, those for which all eight resamples agree, 15-23% are wrong on FinQA. There the probes have a significant advantage over output-level baselines in detecting hallucinations, holding 0.68-0.77 AUROC while the best baselines fall to 0.55-0.63, across Qwen3-8B, Llama-3.1-8B, and Gemma-2-9B. Our results suggest that probing can be a cost-effective triage mechanism for routing LLM answers to human review and quality control procedures in high-stakes financial applications. Code and data are available at https://github.com/richardzhewang/confidently-wrong.
