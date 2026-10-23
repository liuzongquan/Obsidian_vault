---
title: "A Reality Check of Inference-Time Context Augmentation Methods"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30983"
tags: ["上下文增强", "推理时干预", "评测可靠性"]
---

# A Reality Check of Inference-Time Context Augmentation Methods

统一评测五类推理时上下文增强方法，发现部分准确率提升只是决策边界附近的扰动而非真实改进。

[阅读原文](https://arxiv.org/abs/2610.30983)

## 内容

arXiv:2610.30983v1 Announce Type: new
Abstract: Large language models (LLMs) often fail to utilise the context given in the input, resulting in hallucinations or a fallback to parametric knowledge. Context augmentation methods aim to improve model performance by modifying the input, from inserting filler tokens that add computational time to adding relevant content such as elaboration of a context during inference. However, these methods have been evaluated in isolation and only by their performance gains, leaving it unclear how they compare and whether they reliably improve performance. In this paper, we present an evaluation framework spanning five methods that differ in how informative the inserted content is and apply them at the sentence level across seven models spanning multiple sizes on three datasets. We find that accuracy gains are not always genuine improvements but undirected perturbations: the methods correct some predictions while breaking others, particularly when the inserted text allows only for more computational time. Our analysis reveals that methods that bring no additional content primarily change model predictions near the decision boundary. Our findings highlight the need to evaluate the reliability of the accuracy gains before adopting them in practice.
