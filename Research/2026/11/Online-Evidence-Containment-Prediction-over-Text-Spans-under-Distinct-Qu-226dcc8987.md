---
title: "Online Evidence-Containment Prediction over Text Spans under Distinct Queries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41384"
tags: ["OECP", "证据包含", "在线回归"]
---

# Online Evidence-Containment Prediction over Text Spans under Distinct Queries

将嵌套文本区域验证形式化为在线证据包含预测，并给出近线性与对数遗憾的学习器。

[阅读原文](https://arxiv.org/abs/2610.41384)

## 内容

arXiv:2610.41384v1 Announce Type: new
Abstract: Evidence-grounded NLP systems often verify nested text regions sequentially, so verifying one region constrains others. We formalize this as Online Evidence-Containment Prediction (OECP): each candidate is predicted before exact verification and queried at most once. Span containment is exactly a triangular 2D product order, making OECP distinct-query online isotonic regression. With multiple admissible targets, worst-case regret is near-linear, $\widetilde{\Theta}(m\_{\mathrm{eff}})$, in the effective scale given by endpoint-rank compression; a single fixed target, as in standard QA, admits an explicit polynomial-time learner with optimal $\Theta(\log m\_{\mathrm{eff}})$ regret, run on real NQ episodes. On Natural Questions, containment yields a large deductive gain plus a smaller learned gain on unresolved candidates, reproduced across two backbones and DPR hierarchies. Expected Search-space Reduction (ESR) turns these probabilities into decisions, localizing evidence in fewer verifier calls on SciFact, ERASER, and DPR hierarchies; on DPR hierarchies under call budgets it outperforms four recent external selectors and raises fixed-reader F1 over learned and generator-greedy scheduling.
