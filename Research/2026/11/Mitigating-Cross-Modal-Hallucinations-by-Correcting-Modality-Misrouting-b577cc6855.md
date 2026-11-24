---
title: "Mitigating Cross-Modal Hallucinations by Correcting Modality Misrouting in Omnimodal LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18141"
tags: ["CaRe", "模态误路由", "跨模态幻觉"]
---

# Mitigating Cross-Modal Hallucinations by Correcting Modality Misrouting in Omnimodal LLMs

提出免训练推理时方法CaRe，用文本模态探针识别模态误路由并做残差干预，在CMM与AVHBench上优于基线。

[阅读原文](https://arxiv.org/abs/2610.18141)

## 内容

arXiv:2610.18141v2 Announce Type: replace
Abstract: Omnimodal large language models (OLLMs) are susceptible to cross-modal hallucinations under audio-visual interference. We find that, for a substantial fraction of incorrect joint predictions, the question-relevant unimodal branch can still recover the correct answer, suggesting that task-relevant evidence can remain recoverable from the relevant modality even when it is not reflected in the joint prediction. We refer to this recoverable failure pattern as \emph{modality misrouting}. We propose CaRe (Conflict-aware Residual Intervention), a training-free inference-time method for identifying and correcting modality misrouting. CaRe uses a text-only modality probe to identify a candidate modality-specific counterfactual branch, and flags potential misrouting when its prediction conflicts with the original joint prediction. For such cases, CaRe computes a residual direction from the discrepancy between the counterfactual and fused representations and uses it to steer the original multimodal state toward the relevant modality evidence, while retaining both modalities in the original audio-visual inference path. The intervention strength is adapted based on the confidence of the counterfactual branch. Experiments on CMM and AVHBench across two OLLMs show that CaRe consistently outperforms the evaluated inference-time hallucination-mitigation baselines.
