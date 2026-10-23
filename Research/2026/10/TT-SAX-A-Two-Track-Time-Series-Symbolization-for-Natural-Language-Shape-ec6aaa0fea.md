---
title: "TT-SAX: A Two-Track Time Series Symbolization for Natural Language Shape Querying"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30593"
tags: ["TT-SAX", "时间序列", "形状查询"]
---

# TT-SAX: A Two-Track Time Series Symbolization for Natural Language Shape Querying

提出双轨SAX符号化，增加跨段趋势字母以匹配查询形容词，在NLQTSBench形状查询上优于六种经典方法。

[阅读原文](https://arxiv.org/abs/2610.30593)

## 内容

arXiv:2610.30593v1 Announce Type: cross
Abstract: Natural language querying for time series databases aims to let users find what they need in long histories of data by asking in plain language. Shape queries ask how a series moves. They are the main challenge of this task. Recent work makes them feasible by using symbolization as a bridge between the query and the long history. However, existing symbolizations were designed for compression, similarity indexing, or classification. What a symbolization should provide for natural language querying has not been systematically studied. We therefore examine the definitions of six classical symbolizations against this task and identify three limitations. (1) Direction is missing from the string, (2) direction is measured at too small a scale, and (3) the letters are arbitrary. Three design principles follow. We follow these principles and make a minimal redesign of SAX called TT-SAX (two-track SAX). The level letters stay. Each segment gains a trend letter. It is measured across neighboring segments rather than inside one, and graded to match the adjectives that queries use. We conduct extensive experiments on the public NLQTSBench benchmark, comparing TT-SAX with the six classical symbolizations across six LLMs. TT-SAX outperforms all six on shape queries, and ablations trace its gains back to the three limitations one by one. This paper is the first systematic study of time series symbolization with natural language querying as the design goal. It provides a foundation for future research on this task. Our code is available at https://github.com/Atlamtiz/tt-sax.
