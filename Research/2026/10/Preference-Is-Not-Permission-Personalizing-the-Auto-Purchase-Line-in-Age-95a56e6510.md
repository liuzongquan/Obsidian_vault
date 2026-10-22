---
title: "Preference Is Not Permission: Personalizing the Auto-Purchase Line in Agentic Commerce"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29216"
tags: ["自动购买", "授权边界", "智能体商务"]
---

# Preference Is Not Permission: Personalizing the Auto-Purchase Line in Agentic Commerce

提出智能体商务自动购买边界任务，发现模型常在证据不足时自主承诺，个体边界可由少量标签预测。

[阅读原文](https://arxiv.org/abs/2610.29216)

## 内容

arXiv:2610.29216v1 Announce Type: cross
Abstract: Personalized shopping benchmarks ask which item fits the user; we ask how far an agent may commit on that item, and pose learning the individual's auto-purchase line as a task. The boundary is evidence-conditioned and three-valued: whether committing is appropriate depends on the sufficiency of product information (warrant), reversibility, price against the user's norm, and urgency, not only on fit; and the natural output is don't buy, confirm first, or buy automatically. Across sixteen instruction-tuned models, autonomous commitment is misaligned with a human authorization reference in which fifteen annotators, role-playing the delegating principal from a given profile, choose the furthest action they would allow without confirmation: models commit even when fit is low and when their own evidence flag reports the warrant missing. This is overreach. The line is individual: these raters disagree, yet the disagreement is structured and partly predictable from a person's own other labels. A shallow learner on a few dozen of a person's own labels predicts their held-out auto-purchase line at a median of 0.79 by 30-40 labels, outperforming every evaluated prompt$\times$model configuration, including a per-annotator oracle over 80 configurations; the learned boundary does not transfer across domains. We release the counterfactual benchmark, human authorization reference, and annotation protocol after acceptance.
