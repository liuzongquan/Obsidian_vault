---
title: "Definitions, Label Names, or Demonstrations? Auditing What Governs LLM Annotation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09457"
tags: ["LLM标注", "反事实审计", "编码规范"]
---

# Definitions, Label Names, or Demonstrations? Auditing What Governs LLM Annotation

论文用反事实审计发现 LLM 标注很少遵循重新分配的类别定义，微调反而强化原有标签映射，检索示例则部分有效。

[阅读原文](https://arxiv.org/abs/2611.09457)

## 内容

arXiv:2611.09457v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used to annotate social-science texts, but high accuracy does not establish that they apply researcher-supplied category definitions: predictions may instead reflect prior associations with category labels or labeled demonstrations. We introduce a counterfactual audit that reassigns definitions among output labels, distinguishing adherence to supplied definitions from preservation of a dataset's original mapping. Across three political-text datasets, models rarely follow reassigned definitions, and standard fine-tuning strengthens the original mapping without reliably increasing definition adherence. We then study retrieval-augmented annotation. Retrieving the nearest training examples generally outperforms retrieving examples separately within each category despite using fewer demonstrations. On the two tasks with substantial gains, direct \(k\)-nearest-neighbor classification recovers 74--93\% of the improvement, indicating that neighborhood labels provide much of the predictive signal. Relabeling fixed demonstrations redirects predictions, whereas aligning demonstrations with reassigned definitions substantially increases adherence to the new mapping. Thus, accuracy-improving interventions need not increase codebook adherence; definitions, category labels, demonstrations, retrieval, and training data should be aligned and validated jointly.
