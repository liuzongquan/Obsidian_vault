---
title: "Toward Reliable LLM Evaluation: Process-Aware Measurement and Auditable Collaboration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.08229"
tags: ["PALS", "过程评估", "协作评测"]
---

# Toward Reliable LLM Evaluation: Process-Aware Measurement and Auditable Collaboration

提出过程级评估方法PALS与协作评测框架CoEvalChain，指出50轮配置匹配评测排名反转概率达42%。

[阅读原文](https://arxiv.org/abs/2602.08229)

## 内容

arXiv:2602.08229v2 Announce Type: replace
Abstract: Black-box benchmark evaluation is widely used to compare LLMs, yet reported scores alone provide an incomplete picture of outcome reliability, reasoning stability, and the trustworthiness of evaluation procedures. Our analysis of 50 configuration-matched rounds reveals ranking inversion probabilities up to 42%. Repeated evaluation characterizes score variability and uncertainty, but even stable aggregate scores offer limited evidence of stepwise reasoning support or procedural integrity. We introduce a process-level evaluation method Process-Aware Likelihood Support (PALS), which extracts stepwise predictive-support evidence in a single scoring round. Interpreted through sequence-level conditional cross-mutual information, PALS quantifies the incremental predictive contribution of a preceding reasoning step by comparing the same target with that step retained or removed. Complementing these process diagnostics, we develop CoEvalChain (A Collaborative Evaluation Blockchain), a framework for collaborative LLM evaluation that supports outcome reliability and procedural integrity through repeated assessment, robust aggregation, blockchain-backed commitments, and auditable reporting. Controlled experiments show that PALS responds to disrupted reasoning dependencies and captures support variability across repeatedly sampled next steps. Across five open-weight models and five benchmarks, collaborative evaluation yields lower round-level score dispersion than centralized evaluation in 22 of 25 settings. Single-round PALS measurements on shared references and model-generated traces show negative associations with repeated-score variability, providing complementary evidence beyond outcome scores. Our integrity analysis further clarifies the scope of CoEvalChain's procedural safeguards and the trust assumptions underlying reliable collaborative aggregation.
