---
title: "Persona Perspectives: Adopting Viewpoints Reorganizes Representations in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06848"
tags: ["人格提示", "表征几何", "安全监测"]
---

# Persona Perspectives: Adopting Viewpoints Reorganizes Representations in LLMs

发现政治人格提示系统性改变词向量与语义轴对齐，并使无Persona训练的真伪/道德分类器产生偏向。

[阅读原文](https://arxiv.org/abs/2611.06848)

## 内容

arXiv:2611.06848v1 Announce Type: new
Abstract: Common methods for monitoring features in large language models (LLMs) such as linear probes and sparse autoencoders (SAEs) assume that features maintain a consistent representation across contexts. LLMs, however, can flexibly adopt different perspectives or "personas" that suggest different underlying systems of conceptual relations. In this paper, we examine whether prompting an LLM to adopt a persona alters the representational geometry of the model's latent space. We extract representations of over 9,000 common words and 33 semantic axes from models adopting liberal and conservative political personas and compare these against two neutral baselines. We find that persona conditioning systematically alters both the projections of words onto semantic axes and the alignments among the axes themselves in directions consistent with the specified ideology. We then test the implications of this reorganization for two safety-relevant features: truthfulness and morality. Linear probes, SAE-based classifiers, and classifiers built from manually selected word representations, all trained without a persona, produce divergent results when applied to models conditioned on political personas, producing politically slanted ratings of truth and morality on controversial statements. These findings suggest that internal representations, as they are conventionally extracted, can exhibit different geometric relations when the model adopts personas, potentially undermining monitoring efforts.
