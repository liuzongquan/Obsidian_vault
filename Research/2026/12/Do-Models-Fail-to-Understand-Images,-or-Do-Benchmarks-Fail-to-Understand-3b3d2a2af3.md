---
title: "Do Models Fail to Understand Images, or Do Benchmarks Fail to Understand Models? Probing Image Utility and Understanding in MNER"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02145"
tags: ["多模态NER", "图像效用", "基准设计"]
---

# Do Models Fail to Understand Images, or Do Benchmarks Fail to Understand Models? Probing Image Utility and Understanding in MNER

重新审视多模态命名实体识别，发现多数图像对判别不必要，随机换图性能几乎不变。

[阅读原文](https://arxiv.org/abs/2612.02145)

## 内容

arXiv:2612.02145v1 Announce Type: new
Abstract: Research on multimodal named entity recognition (MNER) has largely focused on methods for resolving image-text mismatch, often reporting that text-only baselines are not competitive and that multimodal models lack visual understanding. We argue that this conclusion is partly an artifact of task design. We revisit the role of the visual modality using six multimodal large language models (MLLMs), comparing text-only, image-only, and image+text inputs on three datasets. Our results show that images barely affect performance in these textually dense Twitter datasets. Across three popular multimodal benchmarks, namely Twitter15, Twitter17, and MNER-MI, we find that textual examples are usually sufficient to identify entities, and only a small fraction of examples contain images necessary for disambiguation. Replacing an image with a random one leaves model performance essentially unchanged, and image-text fine-tuning improves only marginally over text-only, indicating that models rely on image content far less than assumed. A human study on 500 samples confirms that more than ninety percent of the images are not necessary for MNER, with only a small subset adding signal.
