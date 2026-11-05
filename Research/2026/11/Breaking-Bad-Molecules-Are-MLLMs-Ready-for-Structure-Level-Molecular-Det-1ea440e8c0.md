---
title: "Breaking Bad Molecules: Are MLLMs Ready for Structure-Level Molecular Detoxification?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.10912"
tags: ["ToxiMol", "分子毒性修复", "MLLM评测"]
---

# Breaking Bad Molecules: Are MLLMs Ready for Structure-Level Molecular Detoxification?

发布ToxiMol基准与ToxiEval评估，系统评测43个通用多模态大模型的分子毒性修复能力。

[阅读原文](https://arxiv.org/abs/2506.10912)

## 内容

arXiv:2506.10912v5 Announce Type: replace
Abstract: Toxicity remains a leading cause of early-stage drug development failure. Despite advances in molecular design and property prediction, the task of molecular toxicity repair, generating structurally valid molecular alternatives with reduced toxicity, has not yet been systematically defined or benchmarked. To fill this gap, we introduce ToxiMol, the first benchmark task for general-purpose Multimodal Large Language Models (MLLMs) focused on molecular toxicity repair. We construct a standardized dataset covering 11 primary tasks and 660 representative toxic molecules spanning diverse mechanisms and granularities. We design a prompt annotation pipeline with mechanism-aware and task-adaptive capabilities, informed by expert toxicological knowledge. In parallel, we propose an automated evaluation framework, ToxiEval, which integrates toxicity endpoint prediction, synthetic accessibility, drug-likeness, and structural similarity into a high-throughput evaluation chain for repair success. We systematically assess 43 mainstream general-purpose MLLMs and conduct multiple ablation studies to analyze key issues, including evaluation metrics, candidate diversity, and failure attribution. Experimental results show that although current MLLMs still face significant challenges on this task, they begin to demonstrate promising capabilities in toxicity understanding, semantic constraint adherence, and structure-aware editing.
