---
title: "The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03512"
tags: ["Montage Risk", "T2V安全", "语义风险"]
---

# The Montage Risk: Probing Emergent Semantic Harms in Text-to-Video Generation

定义文本生成视频的蒙太奇风险，并测试多种T2V模型与检测方法。

[阅读原文](https://arxiv.org/abs/2612.03512)

## 内容

arXiv:2612.03512v1 Announce Type: cross
Abstract: With the widespread dissemination of high-quality AI-generated videos on social media platforms, their potential safety risks have drawn increasing attention. However, the narrative mechanisms through which implicit harmful semantics emerge from temporal relationships in T2V generation remain insufficiently characterized. Inspired by the cinematographic theory of "Montage", we define a novel safety risk termed "Montage Risk". This phenomenon occurs when locally benign or neutral video segments are concatenated to induce or amplify globally harmful semantics through temporal correlation. Specifically, we systematize this risk into three narrative patterns: Semantic Anchoring, State Mutation, and Spatiotemporal Interleaving. Extensive experiments across six mainstream T2V models reveal that these patterns produce a substantial volume of disturbing content. For Veo3-fast alone, 84.9% of generated videos are rated as harmful on Montage Risk-inspired prompts, while both text and frame detectors trigger alarm rates below 6%. More alarmingly, current Video Large Language Models (Video LLMs) exhibit significant shortcomings in identifying such risks, achieving at most only 60.93% accuracy. To further address the challenge, we propose Transition-aware Semantic Bias Detection (TSBD), a lightweight, embedding-based screening method that identifies potential risks by quantifying harmful semantic shifts and narrative inconsistencies. TSBD achieves 77.36% detection accuracy, demonstrating the potential of temporal semantic relationships for lightweight risk screening.
