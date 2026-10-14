---
title: "Toward Guarantees for Clinical Reasoning in Vision Language Models via Formal Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.24111"
tags: ["临床推理验证", "VLM", "Z3求解器"]
---

# Toward Guarantees for Clinical Reasoning in Vision Language Models via Formal Verification

提出神经符号验证框架，将放射报告文本自动形式化并用Z3和临床知识库审计VLM推理一致性，在五个胸片基准评估七种VLM。

[阅读原文](https://arxiv.org/abs/2602.24111)

## 内容

arXiv:2602.24111v2 Announce Type: replace-cross
Abstract: Vision-language models (VLMs) show promise in drafting radiology reports, yet they frequently suffer from logical inconsistencies, generating diagnostic impressions unsupported by their own perceptual findings or missing logically entailed conclusions. Standard lexical metrics heavily penalize clinical paraphrasing and fail to capture these deductive failures in reference-free settings. Toward guarantees for clinical reasoning, we introduce a neurosymbolic verification framework that deterministically audits the internal consistency of VLM-generated reports. Our pipeline autoformalizes free-text radiographic findings into structured propositional evidence, utilizing an SMT solver (Z3) and a clinical knowledge base to verify whether each diagnostic claim is mathematically entailed, hallucinated, or omitted. Evaluating seven VLMs across five chest X-ray benchmarks, our verifier exposes distinct reasoning failure modes, such as conservative observation and stochastic hallucination, that remain invisible to traditional metrics. On labeled datasets, enforcing solver-backed entailment acts as a rigorous post-hoc guarantee, systematically eliminating unsupported hallucinations to significantly increase diagnostic soundness and precision in generative clinical assistants.
