---
title: "QD-Rec: Open-Ended Evolution of Recommendations via Quality-Diversity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23470"
tags: ["QD-Rec", "质量多样性", "推荐"]
---

# QD-Rec: Open-Ended Evolution of Recommendations via Quality-Diversity

提出QD-Rec质量-多样性方法，用上下文多臂老虎机选品、基础模型生成假设，构建多样化带理由推荐集。

[阅读原文](https://arxiv.org/abs/2610.23470)

## 内容

arXiv:2610.23470v2 Announce Type: replace-cross
Abstract: Open-ended search combined with foundation models has produced advances such as faster algorithms, new results on open mathematical problems, and self-improving agents. We extend this paradigm to recommendation for decision-making, focusing on decisions where the set of possible choices is fixed but the reasons for choosing them are not. In high-stakes decisions, e.g., which company to acquire or which customer to target, comparing diverse, well-reasoned options can be more useful than a single ranked list. We formalize open-ended recommendation as building a diverse, high-quality set of recommendations, each an item together with a hypothesis, a natural-language reason why the item fits the needs of a decision maker. We propose QD-Rec, a quality--diversity method that selects items with a contextual bandit and generates hypotheses with a foundation model from earlier ones kept in an archive as stepping stones. A new recommendation enters the archive if it is novel or better than its nearest neighbor. Across M&A, customer targeting, and paper and book recommendation, QD-Rec gives the highest mean quality and builds the largest archive in most settings.
