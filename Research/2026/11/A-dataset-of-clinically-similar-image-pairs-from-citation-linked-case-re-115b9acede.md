---
title: "A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31465"
tags: ["PMC-PaIR", "医学图像检索", "病例报告"]
---

# A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval

构建PMC-PaIR临床相似图像对数据集，含86144对图像并提升医学图像检索。

[阅读原文](https://arxiv.org/abs/2611.31465)

## 内容

arXiv:2611.31465v1 Announce Type: cross
Abstract: Retrieving images of patients clinically similar to a given patient can support diagnosis, teaching and research. Training and evaluating retrieval systems requires knowing which images of different patients show the same finding, and existing datasets are small or narrow in scope. We construct PMC-PaIR, a dataset of 86,144 pairs of clinically similar images from 56,013 open-access PubMed Central case reports, which often document rare or challenging presentations. We develop an approach that follows citations, which often link case reports of similar patients. To determine what two linked cases share clinically, it prompts large language models to generate and answer hierarchical questions, from modality to diagnosis and findings, and to match images by caption using the answers. Experts find the pairs highly accurate, and this question-guided approach finds twice as many correct pairs as direct matching. Fine-tuning BiomedCLIP on PMC-PaIR improves retrieval in all modality, anatomy and diagnosis categories tested, for image-only queries and image queries with a short text naming the finding. We release the dataset and the automated pipeline, which can extend PMC-PaIR as new case reports are published.
