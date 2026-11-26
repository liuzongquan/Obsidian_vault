---
title: "The Missing Root: Geometric Imagination Without Images in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33841"
tags: ["空间理解", "物体token", "Qwen3-1.7B"]
---

# The Missing Root: Geometric Imagination Without Images in Large Language Models

提出在单个Transformer序列中混入连续物体token（位姿与有符号距离形状嵌入），在Qwen3-1.7B上加4.4%参数实现二维空间推理。

[阅读原文](https://arxiv.org/abs/2611.33841)

## 内容

arXiv:2611.33841v1 Announce Type: cross
Abstract: This paper proposes a new paradigm and method for giving large language models spatial understanding. Standard language models operate exclusively over discrete words (secondary representations of things rather than continuous space itself), forcing them to guess geometry verbally. Whereas most multimodal approaches equate spatial grounding with camera images or video frames, spatial structure itself is not a picture: it consists of coordinate frames, solid boundaries, and how objects move and relate to each other in continuous space. Motivated by this distinction, we place continuous object tokens combining pose (position, orientation, and scale) and signed-distance shape embeddings alongside word tokens inside a single uninterrupted transformer sequence, allowing language and geometry to attend to each other as object scenes are built and updated step by step. Control tokens switch output automatically between natural-language words and continuous object state updates to a persistent object workspace, while an attention mask blocks earlier prose when generating the answer, so responses must be read directly from settled geometry. To prove this method works, we attach a narrow parallel spatial stream (+4.4% weights) alongside unfrozen Qwen3-1.7B layers. In our two-dimensional tests, the model spawns and transforms multi-object scenes from English descriptions, transfers shapes to held-out nouns, and relies causally on the workspace to answer spatial questions.
