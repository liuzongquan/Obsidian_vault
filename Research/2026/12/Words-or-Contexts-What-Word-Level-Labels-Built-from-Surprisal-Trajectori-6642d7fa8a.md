---
title: "Words or Contexts? What Word-Level Labels Built from Surprisal Trajectories Measure"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05791"
tags: ["surprisal", "词级标签", "上下文偏差"]
---

# Words or Contexts? What Word-Level Labels Built from Surprisal Trajectories Measure

指出词级surprisal轨迹摘要更多反映采样上下文而非词本身，建议报告词间可靠性与拆分项。

[阅读原文](https://arxiv.org/abs/2612.05791)

## 内容

arXiv:2612.05791v1 Announce Type: new
Abstract: Studies of how language models learn words often follow the surprisal of individual words across training and summarise each trajectory by a slope, a final level or a category. We show that such summaries often reflect the contexts sampled for a word more than the word itself. Most words are rare, so their means rest on few contexts and separate words poorly; once surprisal is split into a word-specific and a context-specific term, its measured trend owes little to the first; and in a published set of word categories, nearly all the words placed in atypical categories rest on fewer than five contexts, and they change when the mask positions are drawn again. We recommend reporting, before interpreting differences between words, the between-word reliability of a summary, its word-specific and context-specific terms separately and, for categorical labels, their agreement across independent draws of contexts.
