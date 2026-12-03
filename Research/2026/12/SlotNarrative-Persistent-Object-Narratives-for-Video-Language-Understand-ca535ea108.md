---
title: "SlotNarrative: Persistent Object Narratives for Video-Language Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04866"
tags: ["物体叙事", "Video-LLM", "槽注意力"]
---

# SlotNarrative: Persistent Object Narratives for Video-Language Understanding

提出SlotNarrative以持久物体叙事表示视频，用循环槽注意力与免训练记忆将观测链接为物体级token，仅144视觉token在多个视频QA基准取得强准确率。

[阅读原文](https://arxiv.org/abs/2608.04866)

## 内容

arXiv:2608.04866v2 Announce Type: replace
Abstract: Video large language models (Video-LLMs) often receive videos as sequences of frame or patch features. These inputs retain visual evidence but leave implicit which observations belong to the same object and how its state changes over time. We introduce SlotNarrative, an object-centric Video-LLM that represents a video as persistent object narratives. Recurrent slot attention groups frame features into object-like observations, and a training-free memory links them across time into clip-level object narratives. Each narrative enters the language model as one object identity token, a clip-level appearance reference, and several object state tokens that describe its appearance, geometry, and motion within temporal segments. Shared object embeddings bind the two token types, and segment embeddings locate each state in time. The interface is aligned with a frozen language model on video instruction data. Its length depends on object capacity and segment count, not on the number of frames, which keeps the cached language-model context small. With only 144 visual tokens, SlotNarrative achieves 75.6%, 69.8%, and 55.2% accuracy on MSVD-QA, MSRVTT-QA, and ActivityNet-QA. Average pooling with the same backbones, data, and budget is 6.9 points lower on ActivityNet-QA. Controlled ablations show that memory improves accuracy at the same token budget and that identity and state tokens provide complementary evidence.
