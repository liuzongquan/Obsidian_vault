---
title: "Sledgehammer or Scalpel? A Fine-grained Adaptive Framework for Implicit Hate Speech Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27462"
tags: ["FAID", "隐式仇恨言论", "自适应框架"]
---

# Sledgehammer or Scalpel? A Fine-grained Adaptive Framework for Implicit Hate Speech Detection

提出FAID框架，把隐式仇恨言论分为浅层、定向、上下文依赖三类并分别用微调、知识增强与智能体推理。

[阅读原文](https://arxiv.org/abs/2608.27462)

## 内容

arXiv:2608.27462v2 Announce Type: replace-cross
Abstract: Unlike explicit attacks with obvious profanity, implicit hate speech hides malice within seemingly compliant expressions through metaphors and contextual hints, making its detection in online content review challenging. Many PLM- or LLM-based methods apply the same processing pipeline across samples, which may overlook differences in information requirements and introduce unnecessary computation. We observe that online hate speech is not monolithic but manifests in varied forms. We therefore define three fine-grained categories: Shallow, Targeted, and Context-Dependent. Accordingly, we propose Fine-grained Adaptive Implicit Hate speech Detection (FAID), a novel framework that first performs fine-grained classification and then adapts to specific categories. Specifically, for Shallow samples with surface-identifiable intents, the framework adopts lightweight Prompt-Tuning for rapid classification; for Targeted comments that bind malicious intent to concealed targets, we design knowledge augmentation to iteratively refine the model and reveal hidden targets; for Context-Dependent comments lacking background information, we utilize an agentic framework that automatically generates prompts to evolve context, infer missing background information and identify ambiguous malicious intents. This adaptive architecture focuses computational resources on complex implicit samples while avoiding redundant reasoning for shallow samples. Experiments on four benchmark datasets demonstrate that FAID significantly outperforms SOTA baselines.
