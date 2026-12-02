---
title: "VMFSTREAM: An Online Memory for Story Discovery That Adapts to the News Stream at Two Time Scales"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02360"
tags: ["新闻故事发现", "在线聚类", "vMF"]
---

# VMFSTREAM: An Online Memory for Story Discovery That Adapts to the News Stream at Two Time Scales

提出双时间尺度在线记忆vmfstream，在News14等上B-cubed F1最高0.899且更省资源。

[阅读原文](https://arxiv.org/abs/2612.02360)

## 内容

arXiv:2612.02360v1 Announce Type: cross
Abstract: Online story discovery groups news articles into stories as they arrive. We present vmfstream, an online memory operating at two time scales: a one-time offline adaptation of its sentence encoder on the events of a disjoint year, and gradient-free updates of von Mises-Fisher nodes that accumulate and forget sufficient statistics with every incoming article. With one configuration chosen on a development stream and one run per test set, it reaches B-cubed F1 0.899, 0.861 and 0.877 on News14, WCEP18 and WCEP19, above SCStory and HRSTORY on every metric and test set, though with event labels SCStory does not use. It trains nothing on the stream: on one CPU thread it runs three times faster than SCStory on a GPU, with 1.3 MB of state against 260 to 480 MB. To remove the need for labelled development data, it can instead choose its granularity daily from the silhouette of its clusters, reaching the same level at over a hundred times the cost. With nothing trained, it beats every training-free baseline. LLM-generated node narrations let an LLM reader assign held-out articles at least as well as the human summary, though not significantly better than keywords, and 92% of their claims are entailed by the cited exemplars.
