---
title: "CoDA: A Human-LM Collaborative Codebook Development Assistant for Domain-Specific Text Annotation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24157"
tags: ["CoDA", "标注手册", "人机协作"]
---

# CoDA: A Human-LM Collaborative Codebook Development Assistant for Domain-Specific Text Annotation

论文提出开源工具 CoDA，让人与语言模型协作迭代开发标注手册，在两个真实场景把手册开发时间从数周降至两小时。

[阅读原文](https://arxiv.org/abs/2610.24157)

## 内容

arXiv:2610.24157v1 Announce Type: new
Abstract: We present CoDA, an open-source human-LM collaborative codebook development assistant that helps domain experts develop annotation guidelines for annotating new variables in unstructured text with language models. Existing language model annotation systems primarily focus on downstream classification performance, while assuming the availability of high-quality annotation guidelines, or codebooks. In practice, developing these codebooks is time-consuming and challenging, particularly for concepts that require expert knowledge. CoDA addresses this gap by collaborating with domain experts to iteratively develop codebooks through targeted review of incorrect language model predictions and incorporating expert feedback into the evolving codebook. We demonstrate CoDA on two real-world case studies: extracting health indicators from homelessness case management notes and classifying sentiment of wildlife trafficking posts on social media. Across both domains, CoDA produces codebooks that achieve downstream classification performance comparable to expert codebooks while reducing codebook development time from several weeks to two hours and requiring 5X fewer manually annotated examples. Applying CoDA to generate annotations at scale, we identified 2,410 case notes that contained health discussions or referrals and 10,196 social media posts expressing negative sentiment that may warrant investigation for potential wildlife trafficking. By accelerating codebook development, CoDA helps practitioners use language models to extract domain-specific insights from unstructured text at scale.
