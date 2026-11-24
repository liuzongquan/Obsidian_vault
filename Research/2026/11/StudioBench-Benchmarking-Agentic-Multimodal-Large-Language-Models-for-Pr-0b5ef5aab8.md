---
title: "StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28902"
tags: ["StudioBench", "音视频创作", "多模态Agent"]
---

# StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation

论文发布StudioBench，含160个任务评测MLLM端到端音视频创作，指出缺少有效的检查、选择与修订闭环。

[阅读原文](https://arxiv.org/abs/2611.28902)

## 内容

arXiv:2611.28902v1 Announce Type: new
Abstract: Video generators can now render convincing short clips, yet complete audiovisual works require coordinating visuals, sound, and editing across multiple stages. Existing benchmarks focus on individual generators or video agents under narrower production settings, leaving end-to-end creation by general multimodal large language models (MLLMs) underexplored. We introduce StudioBench, a benchmark comprising 160 tasks across eight video genres and five task types, spanning diverse audiovisual production requirements. Models produce minutes of finished audiovisual content using 33 atomic generation, editing, and inspection tools, without shell access or workflow templates. We evaluate the delivered films, while analyzing reconstructed workflow graphs to characterize production behavior and diagnose failures. Across seven MLLMs, explicit requirements are nearly saturated, yet production quality varies substantially in picture clarity and composition, object structure, motion, and lip sync. All models spontaneously organize multi-stage production workflows without predefined templates. However, higher-quality models exhibit more selective production workflows, whereas additional tool calls alone show little association with quality. These findings identify the missing quality loop of effective inspection, selection, and revision as a key bottleneck in productive audiovisual creation.
