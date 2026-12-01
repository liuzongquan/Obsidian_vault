---
title: "Unsupervised Emotion Pattern Discovery in Long-Form Speech via Acoustic Clustering and Language Model Interpretation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38916"
tags: ["语音情感识别", "无监督聚类", "LLM解释"]
---

# Unsupervised Emotion Pattern Discovery in Long-Form Speech via Acoustic Clustering and Language Model Interpretation

提出无监督长语音情感分析框架，结合说话人分离、Wav2Vec2.0特征聚类并由LLM解释簇。

[阅读原文](https://arxiv.org/abs/2611.38916)

## 内容

arXiv:2611.38916v1 Announce Type: new
Abstract: Speech emotion recognition is a key task in affective computing and multimedia analysis. However, most existing systems rely on supervised learning with predefined emotion categories and labeled data, making them unsuitable for long-form, real-world conversations where emotional states evolve over time and manual annotation is costly or impractical. In this work, we propose an unsupervised framework for emotion analysis in extended spoken interactions. The method integrates speaker diarization, acoustic feature extraction via a fine-tuned Wav2Vec2.0 model, and clustering techniques to automatically uncover latent emotional patterns without the need for labeled datasets. A distinctive contribution of our approach is the use of Large Language Models to interpret the resulting clusters, generating context-aware, human-readable descriptions that go beyond discrete emotion tags. We evaluate the system on multi-speaker conversations across diverse topics, comparing three analysis strategies: audio-only, text-only, and a hybrid approach that combines acoustic and linguistic cues. Results show that the hybrid method yields the most coherent and interpretable emotional analyses, preserving contextual consistency and supporting nuanced affective interpretations. The proposed framework offers a scalable and domain-adaptable solution for emotion-rich speech analysis, opening new opportunities in customer service, media monitoring, and empathic human-computer interaction. The code is publicly available at: https://github.com/justivanr/unsupervised\_emotion\_discovery.
