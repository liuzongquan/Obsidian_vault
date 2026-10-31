---
title: "Few-Shot Fairness: Unveiling LLM's Potential for Fairness-Aware Classification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2402.18502"
tags: ["FABLE", "批次公平性", "表格分类"]
---

# Few-Shot Fairness: Unveiling LLM's Potential for Fairness-Aware Classification

提出批处理LLM框架FABLE，联合处理多个测试实例并打乱批次投票，在三个表格分类数据集上改善群体公平性。

[阅读原文](https://arxiv.org/abs/2402.18502)

## 内容

arXiv:2402.18502v2 Announce Type: replace
Abstract: Large Language Models (LLMs) are increasingly being employed for downstream tasks such as tabular classification, where predictions can directly influence individuals in high-stakes domain such as hiring, education and criminal justice. As the adoption of LLMs for such decision making tasks continues to grow, ensuring fairness in their predictions becomes increasingly important. Existing approaches to ensure fairness in tabular data, typically process test instances independently, limiting the models awareness of the demographic composition and predictions of other instances, which is particularly important for reasoning about group-level fairness. To address this limitation, we propose FABLE (FAir Batch-based LLM framEwork) for tabular classification, a batch-based framework that jointly processes multiple test instances, enabling LLMs to reason over demographic information and prediction outcomes within a batch. To mitigate positional bias introduced by batch processing, the framework generates multiple shuffled versions of each batch and aggregates the resulting predictions through voting. We evaluate FABLE on three tabular classification datasets using three popular LLMs and four prompting configurations spanning zero-shot, few-shot, direct, and self-reflective prompting. Experimental results demonstrate that incorporating demographic information and explicit fairness constraints enable LLMs to achieve substantial fairness improvements across diverse datasets and fairness notions, highlighting their potential as fairness reasoners for tabular classification and promoting more equitable and accountable decision-making.
