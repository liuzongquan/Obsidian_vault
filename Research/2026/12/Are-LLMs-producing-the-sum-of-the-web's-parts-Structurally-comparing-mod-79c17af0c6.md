---
title: "Are LLMs producing the sum of the web's parts? Structurally comparing model and human visual corpora"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04369"
tags: ["生成网页", "CrUX", "结构对比"]
---

# Are LLMs producing the sum of the web's parts? Structurally comparing model and human visual corpora

以52万真实站点为参照比较四个前沿模型生成网页的结构，发现模型元素词汇相似但组合更窄、嵌套更浅。

[阅读原文](https://arxiv.org/abs/2612.04369)

## 内容

arXiv:2612.04369v1 Announce Type: cross
Abstract: Generative models can produce individual artifacts that closely approximate web-made ones, but their differences at the level of individual generations may be too particular to those examples to make a generalizable hypothesis about their distinctiveness. We therefore study what separates the machine web and the web at the ecosystem level. We examine whether there are recurring properties across the generations of four frontier model families and a sample of the web, and whether those properties distinguish them. We sample real-world sites from the open web using Google's Chrome User Experience Report (CrUX) dataset (520k+ from 2016-2026 with a website that could be captured), and use these as references for synthetic briefs that LLMs produce generations from (500 being custom generated and 47k+ from the Web2Code dataset). This allows us to compare the `web' and the machine web based on the same design intent, and to conduct this comparative analysis by looking at generative populations. We consider how the behavior of our structural findings change with sample sizes (with a matched set of generations to 500 web references and a fuller set of pages from the web, that is 800 times its size). We observe that models use much of the same vocabulary of elements as webs but compose those elements differently, producing a narrower set of recurring combinations. These structural properties distinguish web and machine artifacts and generations from different model families. We find that models fill more of their pages with compositions found in other generations, but the patterns they reuse are less deeply nested and rarely sample directly from the web reference corpus.
