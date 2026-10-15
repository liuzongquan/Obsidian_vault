---
title: "Old Ideas, Novel Problems: The Instability of LLM-Based Novelty Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02022"
tags: ["新颖性评估", "OpenReview", "评审稳定性"]
---

# Old Ideas, Novel Problems: The Instability of LLM-Based Novelty Evaluation

系统研究LLM新颖性评审设计，发现提示措辞等微小改动可使配对准确率变化超50点甚至低于随机，检索与更多推理预算帮助有限。

[阅读原文](https://arxiv.org/abs/2610.02022)

## 内容

arXiv:2610.02022v2 Announce Type: replace
Abstract: AI-based ideation systems are often evaluated on the novelty of their ideas, and that judgment is increasingly delegated to large language models. Such judges are typically built ad hoc and validated, if at all, on human-authored papers rather than on the generated ideas they are meant to score. So, how do novelty judges perform? Not well. We present a systematic controlled study of novelty evaluation design choices. We build an evaluation set automatically, mining OpenReview for passages where reviewers explicitly affirm or dispute a paper's originality and keeping only submissions with unanimous agreement at the extremes of their research area; we pair these with ideas from a vanilla LLM generator. Across six judges, we find that seemingly small prompt design choices have large consequences; e.g., simply telling the judge that reviewers found one idea novel and the other not can change its verdict on more than half of the identical idea pairs it is shown, shifting pairwise accuracy by over 50 points and occasionally pushing it below chance. The same change helps one judge and hurts another. Retrieval and larger reasoning budgets help little, and two purpose-built novelty evaluators are outperformed by our cheapest prompted baseline. These results raise questions about reported novelty gains of automated ideation systems, and call for robust novelty evaluation methods.
