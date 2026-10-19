---
title: "Rep2Text: Decoding Full Text from a Single LLM Token Representation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.06571"
tags: ["Rep2Text", "隐表示重构", "隐私风险"]
---

# Rep2Text: Decoding Full Text from a Single LLM Token Representation

Rep2Text从单个隐表示重建原文，约16词短文本可恢复近半原词并保留整体语义，提示隐私风险。

[阅读原文](https://arxiv.org/abs/2511.06571)

## 内容

arXiv:2511.06571v4 Announce Type: replace
Abstract: Large language models represent text as hidden numerical patterns, but what information these representations actually contain remains a mystery. Can we recover the original text from just one of them? In this paper, we introduce Rep2Text, a method designed to answer this question by reconstructing text from a single hidden representation. We find that these representations preserve much more information than we might expect. For short texts of about 16 words, Rep2Text can recover roughly half of the original words while preserving their overall meaning. As the text gets longer, recovering the exact wording becomes harder, but the main ideas can still be recovered. These findings offer a new way to understand what language models store internally and highlight potential privacy risks, as hidden representations may reveal parts of the original input.
