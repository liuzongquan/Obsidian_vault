---
title: "ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01254"
tags: ["ScamWeb", "诈骗网页", "多模态基准"]
---

# ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages

发布ScamWeb多模态多语种诈骗网页基准，含万级网页与3416个带依据标注样本，并提出免训练基线ScamDet。

[阅读原文](https://arxiv.org/abs/2612.01254)

## 内容

arXiv:2612.01254v1 Announce Type: cross
Abstract: Rampant cyber-enabled fraud has escalated into a severe global public-safety crisis, causing massive economic losses and grave threats to social stability. Existing public datasets primarily focus on narrow forms of online fraud, such as phishing or brand impersonation, and typically provide coarse labels, which hinders comprehensive understanding of cybercrime in the real world. We present ScamWeb, a high-quality multimodal and multilingual benchmark for cyber-enabled fraud webpages. It contains over 10,000 curated webpages covering 25 cyber-enabled fraud subtypes, each including full-page screenshots and audited MHTML evidence. In particular, 3,416 fraudulent webpages are annotated with bounding boxes with human-written rationales for explainable analysis. We further propose ScamDet, a unified framework designed for joint tasks of fraud detection, multiclass classification, evidence grounding, and rationale generation. It is a training-free LLM-VLM baseline that integrates URL, textual, visual, and structural webpage information through staged multimodal reasoning. Experimental results show that, although binary fraud detection has become increasingly achievable, fine-grained subtype recognition and grounded evidence localization remain challenging. These results demonstrate the notable gap between current capabilities and the requirements of practical cybercrime understanding. By providing fine-grained annotations, unified evaluation tasks, and baselines, ScamWeb lays a reproducible foundation for developing transparent anti-scam tools for online platforms and public-safety practitioners. The dataset and code will be made publicly available upon acceptance.
