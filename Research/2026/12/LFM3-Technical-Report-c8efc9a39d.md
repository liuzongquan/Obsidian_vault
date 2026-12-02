---
title: "LFM3 Technical Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 87
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00514"
tags: ["LFM3", "端侧多模态", "2B模型"]
---

# LFM3 Technical Report

发布LFM3技术报告，6个2B级端侧多模态模型，开放权重并覆盖视觉语音。

[阅读原文](https://arxiv.org/abs/2612.00514)

## 内容

arXiv:2612.00514v1 Announce Type: cross
Abstract: We present LFM3, the third generation of Liquid Foundation Models: a family of natively multimodal models designed to run on phones, laptops, robots, and other edge devices. The first release contains six 2B-class models built on a single pre-trained backbone: models for local agents, vision, speech, joint audio-visual understanding, and fast decisions in pipelines. We used automated hardware-in-the-loop search to design the backbone together with three new multimodal components. The Liquid vision encoder matches the accuracy of the Qwen3.5-2B vision encoder at 2.2x lower compute, a causal audio encoder processes speech while the user is still talking, and the LiquidCodec speech codec decodes at 87x real time on a single CPU thread. The backbone combines gated short convolutions with sliding-window and global attention, so only a quarter of its layers keep a cache that grows with context. The backbone is pre-trained on 22T tokens, with the context window extended to 256K tokens. The text model averages 49.4 over 29 scores on agent, tool-use, coding, instruction-following, knowledge, and long-context benchmarks, against 47.2 for Qwen3.5-9B. The vision-language model averages 71.4 over 62 vision benchmarks, between Gemini 3.5 Flash Lite (70.0) and GPT-5.6 Luna (73.4). The audio model handles speech recognition, synthesis, and translation in 18 languages, with the lowest multilingual error rate (6.03 averaged over nine languages) among the models evaluated on all nine languages and the highest UTMOSv2 naturalness score (3.83) among the models evaluated on speech synthesis. The omni-modal model leads the larger Qwen2.5-Omni-7B by 8.8 points on the Daily-Omni audio-visual benchmark. All models are released with open weights.
