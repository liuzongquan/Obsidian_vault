---
title: "Where They Appear Tells Who They Are: Book-Level Character Clustering in Manga"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35895"
tags: ["漫画角色聚类", "Manga109", "出现位置"]
---

# Where They Appear Tells Who They Are: Book-Level Character Clustering in Manga

[阅读原文](https://arxiv.org/abs/2611.35895)

## 内容

arXiv:2611.35895v2 Announce Type: replace
Abstract: Grouping all appearances of the same character throughout a manga volume is a basic step toward story understanding. We study this task, book-level manga character clustering, in which the number of characters is not known in advance. Visual similarity alone is an unreliable cue: the same character may look substantially different across pages, while different characters may look alike. We observe that a character who has appeared recently is likely to appear again nearby, so where characters appear across pages and panels provides identity evidence beyond appearance. We propose presence-aware agglomeration, a trainable clustering method that progressively merges instances into groups, scoring each merge by visual similarity and group-level relative presence, which measures whether one group appears where the other is relatively active and is updated as groups grow. On Manga109, our method achieves the best clustering performance at both the book and page levels. It also improves clustering when transferred to another manga dataset without retraining and when combined with general-purpose visual encoders. Code will be made publicly available.
