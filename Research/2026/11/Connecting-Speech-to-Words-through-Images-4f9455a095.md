---
title: "Connecting Speech to Words through Images"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.16807"
tags: ["语音词表", "视觉接地", "无监督词发现"]
---

# Connecting Speech to Words through Images

提出仅用图像与其口语描述、无需文本监督建立书面词与口语词映射的方法，在口语词检索与关键词检测上优于神经基线。

[阅读原文](https://arxiv.org/abs/2606.16807)

## 内容

arXiv:2606.16807v2 Announce Type: replace
Abstract: How can we learn the mapping between written words and their spoken counterparts in the absence of explicit textual supervision? We present a visually grounded method for building a vocabulary of spoken words using only images and their spoken descriptions. First, image captioning systems are used to build a vocabulary of written words representing salient visual concepts in the images. For each word, we then find utterances whose image captions contain that word. Then we use an unsupervised word discovery technique to align these utterances to locate instances of the target word. The result is spoken word segments that are linked to written words -- all accomplished without any text supervision. In spoken word retrieval and keyword spotting experiments, the proposed approach outperforms a strong neural baseline while being more interpretable. These results demonstrate the feasibility of the approach in English and motivate future work on low-resource languages without transcripts.
