---
title: "Segment Anything In-Context via Visual Demonstrations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29896"
tags: ["SAYD", "上下文分割", "视觉示例"]
---

# Segment Anything In-Context via Visual Demonstrations

SAYD以视觉示例为提示进行上下文分割，在24个域外基准上超过现有上下文与开放词汇方法。

[阅读原文](https://arxiv.org/abs/2611.29896)

## 内容

arXiv:2611.29896v1 Announce Type: new
Abstract: We present the Segment Anything Model via Visual Demonstrations (SAYD), a foundation model for in-context segmentation. Given visual demos comprising prompt images and their segmentation masks, SAYD segments coherent regions (e.g., objects or their parts) in a query image by establishing visual correspondences between the prompts and the query. SAYD generalizes to previously-unseen segmentation tasks, including those requiring tacit visual knowledge or involving concepts that are difficult to articulate unambiguously in language. We train SAYD on 12 public datasets originally curated for panoptic segmentation using our proposed techniques, including a lightweight mask decoder for prompt-agnostic mask generation and a learning mechanism for recognizing novel query classes absent in the prompts. These innovations enhance both computational efficiency and out-of-domain generalization. Consequently, SAYD significantly outperforms existing methods of in-context segmentation and open-vocabulary segmentation across 24 out-of-domain benchmarks, spanning natural, biological, ecological, cosmological, medical, pathological, and satellite imagery.
