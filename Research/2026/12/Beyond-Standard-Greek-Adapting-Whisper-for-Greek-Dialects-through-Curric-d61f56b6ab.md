---
title: "Beyond Standard Greek: Adapting Whisper for Greek Dialects through Curriculum Multitask Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03953"
tags: ["Whisper", "希腊方言", "课程学习"]
---

# Beyond Standard Greek: Adapting Whisper for Greek Dialects through Curriculum Multitask Learning

论文提出面向希腊方言低资源场景的Whisper适配框架，结合数据增强、多任务学习与分阶段课程，稳定优于常规微调。

[阅读原文](https://arxiv.org/abs/2612.03953)

## 内容

arXiv:2612.03953v1 Announce Type: new
Abstract: In this work, we investigate training strategies for improved Whisper adaptation for Greek dialects under low-resource constraints. We propose a unified framework that integrates three pillars: data augmentation with an adjacent donor language, multitask learning (joint speech recognition and translation), and a staged curriculum. Our curriculum is implemented as a progressive training pipeline, beginning with cross-lingual translation and donor-language supervision, gradually transitioning to dialect-specific ASR. Empirical results across three distinct low-resource settings (Cypriot, Cretan, and Messenian) demonstrate that our method consistently outperforms conventional fine-tuning across various model scales. Furthermore, detailed ablations validate our design choices, confirming that the synergy between curriculum learning and multitask supervision is essential for effective adaptation.
