---
title: "LarkupVideo: Towards Efficient and Grounded Agentic Long-Form Video Question Answering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38051"
tags: ["LarkupVideo", "长视频问答", "智能体检索"]
---

# LarkupVideo: Towards Efficient and Grounded Agentic Long-Form Video Question Answering

提出LarkupVideo智能体长视频问答系统，建带时间戳索引并按需回看，Gemini通过率31.6%→78.9%且成本降89.3%。

[阅读原文](https://arxiv.org/abs/2611.38051)

## 内容

arXiv:2611.38051v1 Announce Type: new
Abstract: Long-form video question answering remains challenging because relevant information can be scattered across hours of footage, making exhaustive video processing expensive and important details easy to miss.
We introduce LarkupVideo, an agentic multimodal retrieval-augmented system that extends existing vision-language models with persistent video memory and query-aware reasoning. Rather than repeatedly processing an entire video, LarkupVideo builds a reusable, timestamped index of speech and visual observations, retrieves evidence relevant to each question, and selectively re-inspects source segments when additional evidence is needed.
We evaluate LarkupVideo in a curated pilot study of 19 predominantly long videos selected from Video-MME, LongVideoBench, and additional recordings. Four vision-language models, Qwen 3.8 Max, Gemini 3.8 Flash, Muse Spark 1.3, and MiniMax M3, are evaluated both as LarkupVideo vision readers and as native full-video baselines, with TwelveLabs Pegasus 1.5 as an external baseline. Answers are evaluated using reference matching and an LLM judge, with difficulty-weighted scores aggregated into a video-level pass rate.
LarkupVideo achieves a higher video-level pass rate with all four readers. Gemini improves from 31.6% to 78.9% while reducing total computational cost by 89.3%, and Muse improves from 78.9% to 84.2% with a 35.8% cost reduction, whereas Qwen and MiniMax incur higher total costs.
These preliminary results suggest that persistent indexing and agentic retrieval can make long-form video understanding more accurate and, for some models, more computationally efficient.
