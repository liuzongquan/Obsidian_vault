---
title: "Can Visual Generation Expand What Unified Multimodal Models Know?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21459"
tags: ["KTP", "统一多模态", "知识迁移"]
---

# Can Visual Generation Expand What Unified Multimodal Models Know?

提出知识迁移探测KTP，发现图像生成训练可让统一多模态模型获得文本监督未覆盖的新知识并通过对齐提升可及性。

[阅读原文](https://arxiv.org/abs/2610.21459)

## 内容

arXiv:2610.21459v1 Announce Type: cross
Abstract: Unified multimodal models (UMMs) receive image-generation supervision that exposes them to visual information not fully documented in text. Can learning to generate images expand what pretrained models know? We introduce Knowledge Transfer Probing (KTP), a controlled protocol that supplies new knowledge through image-generation training and tests its accessibility through text-only question answering. Across seven knowledge categories and three UMMs, we observe direct but uneven transfer from visual supervision to language. Motivated by these observations, we successively introduce Textual Alignment and Interleaved Image--Text Alignment, which connect generation and answering through shared knowledge and interleaved responses, respectively. Guidance on selected entities can improve knowledge access on other entities without QA supervision, with additional gains from interleaved alignment. Further analysis shows that knowledge correctly reproduced in images is often more accessible through text, although substantial gaps remain between the two forms of access. These findings support visual generation as a source of knowledge beyond textual supervision, and motivate joint investigation of training data design and model architecture to make this knowledge more broadly accessible.
