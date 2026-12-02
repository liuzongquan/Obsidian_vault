---
title: "GeoRC: A Benchmark for Geolocation Reasoning Chains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.21278"
tags: ["GeoRC", "地理定位", "推理链"]
---

# GeoRC: A Benchmark for Geolocation Reasoning Chains

GeoRC用GeoGuessr专家构建800条地理定位推理链，发现VLM定位强但解释证据能力弱。

[阅读原文](https://arxiv.org/abs/2601.21278)

## 内容

arXiv:2601.21278v3 Announce Type: replace-cross
Abstract: Vision Language Models (VLMs) are good at recognizing the global location of a photograph -- their geolocation prediction accuracy rivals the best human experts. But many VLMs are startlingly bad at explaining which image evidence led to their prediction, even when their location prediction is correct. In this paper, we introduce GeoRC, the first benchmark for geolocation reasoning chains sourced directly from Champion-tier GeoGuessr experts, including the reigning world champion. This benchmark consists of 800 ground truth reasoning chains across 500 query scenes from GeoGuessr maps, with expert chains addressing hundreds of different discriminative attributes, such as soil properties, architecture, and license plate shapes. We evaluate LLM-as-a-judge and VLM-as-a-judge strategies for scoring VLM-generated reasoning chains against our expert reasoning chains and find that Qwen 3 LLM-as-a-judge correlates best with human-expert scoring. Our benchmark reveals that while large, closed-source VLMs such as Gemini and GPT 5 rival human experts at predicting locations, they still lag behind human experts when it comes to producing auditable reasoning chains. Small open-weight VLMs such as Llama and Qwen catastrophically fail on our benchmark -- they perform only slightly better than a baseline in which an LLM hallucinates a reasoning chain with oracle knowledge of the photo location but no visual information at all. We believe the gap between human experts and VLMs on this task points to VLM limitations at extracting fine-grained visual attributes from high resolution images. We open source our benchmark for the community to use.
