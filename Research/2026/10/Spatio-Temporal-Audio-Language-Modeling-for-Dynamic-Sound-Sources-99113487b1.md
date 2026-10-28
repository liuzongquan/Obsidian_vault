---
title: "Spatio-Temporal Audio Language Modeling for Dynamic Sound Sources"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.14141"
tags: ["ST-AudioQA", "声源轨迹", "空间音频"]
---

# Spatio-Temporal Audio Language Modeling for Dynamic Sound Sources

构建时空音频问答数据集ST-AudioQA与编码器、语言模型，提升声源语义与轨迹联合推理。

[阅读原文](https://arxiv.org/abs/2606.14141)

## 内容

arXiv:2606.14141v2 Announce Type: replace-cross
Abstract: Sound events have semantic identities, locations, and trajectories, yet existing audio-language models typically encode clips as global event content. Conversely, sound event localization models track source directions over time but offer limited semantic coverage for language reasoning. To bridge this gap, we introduce ST-AudioQA, a spatio-temporal audio QA dataset and benchmark built from first-order ambisonic (FOA) renderings of static and moving sound sources. Each scene provides source identity, activity, direction, distance, and motion metadata, enabling dense trajectory supervision and QA about what is sounding, where it is, how it moves, and how sources relate. We further introduce ST-Audio Encoder, which jointly learns event semantics and time-resolved source trajectories, and ST-AudioLM, which exposes these audio tokens to an LLM for spatio-temporal audio QA. Experiments show that this representation improves the balance between semantic preservation and localization and yields stronger reasoning than static spatial and localization-oriented baselines. Beyond the controlled benchmark, ST-AudioLM shows zero-shot transfer to real recordings, with further gains after light adaptation. Project page: https://st-audiolm.github.io/.
