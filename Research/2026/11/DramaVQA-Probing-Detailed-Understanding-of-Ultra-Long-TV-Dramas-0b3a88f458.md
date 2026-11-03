---
title: "DramaVQA: Probing Detailed Understanding of Ultra-Long TV Dramas"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00769"
tags: ["DramaVQA", "超长视频理解", "MLLM基准"]
---

# DramaVQA: Probing Detailed Understanding of Ultra-Long TV Dramas

论文发布基于长篇电视剧的超长视频问答基准DramaVQA，约2万问答对，显示现有多模态模型在数十小时视频上表现明显不足。

[阅读原文](https://arxiv.org/abs/2611.00769)

## 内容

arXiv:2611.00769v1 Announce Type: new
Abstract: Despite recent progress in long-form video understanding, current benchmarks mostly focus on short clips or hour-scale videos. This leaves a major gap in evaluating ultra-long video understanding, where videos often last tens of hours. To bridge this gap, we introduce DramaVQA, a large-scale benchmark built upon long-form TV dramas. Containing approximately 20K question-answering (QA) pairs, the scale of DramaVQA exceeds previous long-video datasets, such as Video-MME and LVBench, by an order of magnitude. Our benchmark has two main features that make it stand out from existing datasets. First, we establish a scalable, LLM-assisted annotation pipeline that uses multimodal large language models (MLLMs) to generate complex questions, followed by strict human checking to ensure high data quality. Second, DramaVQA introduces a multi-level time structure; queries are designed across different video lengths, with the hardest questions requiring overall understanding across the entire drama. Extensive evaluations show that state-of-the-art MLLMs face major challenges when tested on these very long videos, highlighting the need for agentic AI algorithms capable of managing long-term memory. The project is available at https://github.com/xinyuehuo/DramaVQA
