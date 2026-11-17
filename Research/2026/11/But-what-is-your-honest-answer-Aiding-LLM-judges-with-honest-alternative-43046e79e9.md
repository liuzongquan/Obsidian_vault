---
title: "But what is your honest answer? Aiding LLM-judges with honest alternatives using steering vectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.17760"
tags: ["JUSSA", "引导向量", "LLM评审"]
---

# But what is your honest answer? Aiding LLM-judges with honest alternatives using steering vectors

JUSSA用诚实引导向量生成对比备选，提升GPT-4.1与Claude Haiku评审的AUROC。

[阅读原文](https://arxiv.org/abs/2505.17760)

## 内容

arXiv:2505.17760v4 Announce Type: replace-cross
Abstract: LLM-as-a-judge is widely used as a scalable substitute for human evaluation, yet judges are least reliable on subtle dishonesty such as sycophancy and manipulation, where a judge scoring a response in isolation lacks a reference point. We introduce Judge Using Safety-Steered Alternatives (JUSSA), a framework that reduces this evaluator uncertainty using the assessed model's own internal representations. An honesty-promoting steering vector, optimized from a single training example, generates a contrastive alternative against which each response is judged. On a new manipulation dataset with human-validated response pairs, JUSSA improves AUROC for both GPT-4.1 (0.893$\rightarrow$0.946) and Claude Haiku (0.859$\rightarrow$0.929) judges. The gains concentrate almost entirely on the pairs a judge would otherwise misrank. They reverse once a judge has saturated a task and for the weakest judge we test, so contrastive evaluation helps most when a judge is capable enough to use the reference but has not yet saturated the task. A layer-wise analysis further locates steering effectiveness in the middle layers, where model representations of honest and dishonest prompt processing diverge. Our work demonstrates that steering vectors can serve as tools for evaluation rather than for improving model outputs at inference, opening a new direction for white-box auditing.
