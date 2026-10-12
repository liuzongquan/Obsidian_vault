---
title: "Vision Transformers Learn Word Meaning from Images Alone"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13252"
tags: ["DINOv3", "视觉自监督", "词义表征"]
---

# Vision Transformers Learn Word Meaning from Images Alone

发现仅用图像自监督训练的DINOv3能按词义组织图像中的文字，国家-首都对呈现类文本词向量的向量偏移。

[阅读原文](https://arxiv.org/abs/2610.13252)

## 内容

arXiv:2610.13252v1 Announce Type: cross
Abstract: Can a vision model learn what words mean from pixels alone? We show that the two largest DINOv3 vision transformers organize words rendered in images by word meaning, despite being pretrained using self-supervision on images only, without paired captions, class labels, or other language supervision. We derive word representations from embedding differences between word images and matched controls, then test whether semantically related words are neighbors within each model's embedding space, while controlling for spelling similarity. We find that brand names in the same industry group together, as do nouns from the same semantic domain. Country-capital pairs exhibit consistent vector offsets, similarly to word embeddings trained on text. These word representations also align with the representations of the visual object categories they name. DINOv3-H and DINOv3-7B are, to our knowledge, the first self-supervised vision models to show substantial semantic structure for rendered words. Comparisons with text and speech encoders reveal shared structure among representations of the same words. Contrastive alignment with either encoder further strengthened DINOv3-H's word-level semantic structure, while leaving the other finetuned vision models largely unchanged. Image-only training can therefore teach vision models not just what words look like, but also how their meanings relate.
