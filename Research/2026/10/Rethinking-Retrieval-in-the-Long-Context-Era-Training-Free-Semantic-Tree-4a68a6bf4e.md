---
title: "Rethinking Retrieval in the Long-Context Era: Training-Free Semantic Trees for Adaptive Context Construction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34146"
tags: ["语义树", "长上下文检索"]
---

# Rethinking Retrieval in the Long-Context Era: Training-Free Semantic Trees for Adaptive Context Construction

论文提出免训练框架，用语义抽象树指导证据选取并保留原文，在三个LongBench任务上QA-F1较全文提示平均提升1.72，同时减少58.55%答案上下文长度。

[阅读原文](https://arxiv.org/abs/2610.34146)

## 内容

arXiv:2610.34146v1 Announce Type: new
Abstract: Long-context language models can increasingly process entire documents, making full-context prompting a practical alternative to passage retrieval. However, greater capacity determines how much information a model can receive, but not which information best supports a query. This distinction motivates rethinking retrieval: when the full document already fits, can selecting and organizing its evidence improve answering? The challenge is to retain supporting facts and relations while keeping the context focused on the question. To reconcile these goals, we introduce \ours, a training-free framework that uses semantic abstraction to guide selection while retaining original text for answering. \ours constructs a reusable semantic hierarchy from the full document in a single generation, linking node descriptions to source spans. Given a query, structural--semantic scoring and fine-grained lexical attribution nominate shared source nodes; their union with ancestor context preserves structural relations and complete local text. Across four frontier answer models, \ours improves average QA-F1 by 1.72 points over full-context prompting on three LongBench tasks, surpassing the evaluated baselines on the four-model average while reducing answer-context length by 58.55\%. Our code is available at the $\href{https://anonymous.4open.science/r/treefuse-ECFE}{repository}$.
