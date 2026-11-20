---
title: "Generative News Recommendation Reproduces Popularity: A Memorization-Based Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25606"
tags: ["生成式推荐", "热门偏置", "记忆化"]
---

# Generative News Recommendation Reproduces Popularity: A Memorization-Based Analysis

用2000万浏览会话持续训练Llama 3 8B生成新闻标题，发现热门文章被优先记忆与复现，降低信息多样性。

[阅读原文](https://arxiv.org/abs/2611.25606)

## 内容

arXiv:2611.25606v1 Announce Type: cross
Abstract: Text-based generative recommenders can go beyond ranking existing items by directly generating item titles or other textual representations. In the news domain, this raises a societal concern that models may repeatedly surface already popular articles and thereby narrow the diversity of information to which users are exposed. We investigate training-data memorization as one mechanism behind this concentration. Using approximately 20 million browsing sessions from a Japanese news service, we continually trained an instruction-tuned Llama 3 8B model to generate the next article title in a session. The generated-title distribution was more concentrated and less diverse than the distribution of titles observed in the browsing logs. Frequently repeated target titles exhibited greater verbatim and approximate memorization, and more strongly memorized titles were generated in response to a wider range of prompts. These findings support a pathway in which popularity in behavioral logs becomes repeated training text, is preferentially memorized, and is subsequently reproduced by a generative recommender. An exploratory target-level deduplication condition reduced both memorization and output concentration, while substantially reducing the training-set size and recommendation accuracy. Our results suggest that popularity bias in generative recommendation may arise not only from user preferences or ranking objectives, but also from the model's tendency to reproduce frequently encountered strings, with important implications for information diversity on news platforms.
