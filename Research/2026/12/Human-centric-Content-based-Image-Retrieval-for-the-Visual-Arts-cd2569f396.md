---
title: "Human-centric Content-based Image Retrieval for the Visual Arts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03723"
tags: ["图像检索", "艺术图像", "自监督ViT"]
---

# Human-centric Content-based Image Retrieval for the Visual Arts

提出以用户反馈为中心的藝術图像检索框架，用自监督ViT特征加相关性反馈，在WikiArt三种检索标准上均衡迁移。

[阅读原文](https://arxiv.org/abs/2612.03723)

## 内容

arXiv:2612.03723v1 Announce Type: new
Abstract: Content-based image retrieval (CBIR) offers a promising way to navigate the growing digital collections of art images, where textual metadata is often sparse and rarely describes visual content. Existing art-focused CBIR systems rely on convolutional networks fine-tuned for style classification: their embeddings become specialized to artistic style and transfer poorly to other criteria, and they return results without letting the user refine the search. We introduce a human-centric CBIR framework that addresses both limitations by keeping the user in control of what counts as similar. First, it uses a self-supervised vision transformer as a general-purpose feature extractor, without any task-specific fine-tuning. Second, it makes retrieval interactive: over successive rounds, the user marks results as relevant or irrelevant, and the system re-ranks the collection using a Rocchio-style score that combines positive and negative feedback. We evaluate the framework on the WikiArt dataset (81,444 paintings) under three retrieval criteria of different nature, namely artistic style, artist, and Christian iconography, and compare it against the state-of-the-art baseline. The fine-tuned baseline performs well only on style, its training task, whereas the self-supervised encoder transfers evenly across all three criteria. Relevance feedback improves retrieval further but its effect is bounded by the encoder. After a few rounds of simulated feedback, the general-purpose encoder reaches the precision of the specialized state-of-the-art baseline on that baseline's own task, and clearly surpasses it on the others.
