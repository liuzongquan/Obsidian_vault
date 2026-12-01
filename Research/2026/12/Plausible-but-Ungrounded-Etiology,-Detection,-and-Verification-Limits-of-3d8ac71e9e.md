---
title: "Plausible but Ungrounded: Etiology, Detection, and Verification Limits of LLM Hallucination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39468"
tags: ["LLM幻觉", "检测方法", "研究缺口"]
---

# Plausible but Ungrounded: Etiology, Detection, and Verification Limits of LLM Hallucination

综述LLM幻觉的分类框架、成因与检测方法，指出五个待解研究缺口。

[阅读原文](https://arxiv.org/abs/2611.39468)

## 内容

arXiv:2611.39468v1 Announce Type: new
Abstract: Large language models (LLMs) write fluently on almost any topic, and that fluency is what makes their mistakes dangerous: hallucinated content reads as convincingly as correct content, and users often cannot tell the difference. This review explains why LLMs hallucinate and how such errors can be caught. The paper first brings together different taxonomies into a multidimensional framework that incorporates perspectives based on sources (both intrinsic and extrinsic), factuality, and faithfulness, along with some finer aspects such as FRANK, HILT, orientation, modality, and severity. It subsequently describes the origins of hallucination like noisy training data, static parametric knowledge, objectives that prefer likelihood and usefulness, variance in prompts, errors in retrieval, and low visual grounding in multimodal models, and explains its aggravation through such specific areas as medicine, programming, and spatial planning. Additionally, it compares the characteristics of different detection methods, starting from human judgment and reference-based NLI approaches to claim verification, token and semantic entropy, self-consistency, LLM-as-a-Judge, and specialized multimodal detection techniques. Finally, the paper identifies five major research gaps: hallucination origin attribution, calibrated uncertainty, generalization across domains and tasks, multilingual and multimodal robustness, and the reliability of verification methods. Researchers and practitioners building or deploying trustworthy LLM systems will find a map of what is known, what each detector can and cannot see, and what remains unsolved.
