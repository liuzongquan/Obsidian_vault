---
title: "How Do Uncertainty Estimators Align with Hallucination Occurrence in LLMs?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.27016"
tags: ["不确定性估计", "幻觉检测", "LLM可靠性"]
---

# How Do Uncertainty Estimators Align with Hallucination Occurrence in LLMs?

系统评估46种不确定性估计器与LLM幻觉的关系，发现二者关联在不同设置下差异大且常较弱。

[阅读原文](https://arxiv.org/abs/2605.27016)

## 内容

arXiv:2605.27016v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) can hallucinate, but do model uncertainty estimators reliably reveal when they do? Although uncertainty estimators are increasingly used to identify unreliable generations, their relationship with hallucination remains poorly understood and is often taken for granted. We systematically evaluate 46 uncertainty estimators across complementary hallucination settings, covering both intrinsic hallucinations, where outputs are unsupported by the provided context, and extrinsic hallucinations, where claims are unsupported by expected model knowledge. Across four benchmarks and multiple LLMs, we find that the association between uncertainty and hallucination varies widely and is often weak, depending on the hallucination setting and the model under evaluation. These results challenge the use of uncertainty as a direct signal of hallucination and clarify when it provides useful information.
