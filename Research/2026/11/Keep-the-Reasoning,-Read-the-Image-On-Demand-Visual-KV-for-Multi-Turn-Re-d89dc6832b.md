---
title: "Keep the Reasoning, Read the Image: On-Demand Visual KV for Multi-Turn Reasoning VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23769"
tags: ["ShelfKV", "视觉KV缓存", "多轮推理"]
---

# Keep the Reasoning, Read the Image: On-Demand Visual KV for Multi-Turn Reasoning VLMs

提出免训练ShelfKV，将视觉KV保留在CPU并按需换入注意力槽，提升多轮推理VLM准确率。

[阅读原文](https://arxiv.org/abs/2611.23769)

## 内容

arXiv:2611.23769v1 Announce Type: new
Abstract: Reasoning vision-language models (VLMs) think for thousands of tokens before they answer, and retention policies keep the KV cache affordable by pruning it as the reasoning grows. We find that this pruning sacrifices the image in multi-turn conversations: the image and the reasoning share one budget, so the growing reasoning crowds the visual entries out. A chart question that loses 8 points to the full cache when asked first loses 24 points when asked after a round of reasoning. Protecting a small visual reserve from eviction recovers most of this loss, while adding the same slots to the shared budget recovers considerably less. The image therefore lacks protection, not capacity. Based on this finding, we propose ShelfKV, a training-free method that works on top of existing retention policies. It keeps every visual entry in CPU memory and, at each decoding step, swaps the visual entries that the current query scores highest into the attention slots of the text entries it scores lowest. The image is never evicted, yet it occupies attention slots only while it is read. We evaluate ShelfKV on four benchmarks, three of them conversational, with two retention policies and two reasoning VLMs. In conversations, it improves the strongest existing policy, DBTrimKV, by up to 20.3 points at matched GPU memory, and still leads by 8.7 points when DBTrimKV uses twice the memory. It also consistently outperforms a fixed visual reserve of matched GPU memory in these settings, without hurting accuracy on standalone questions. These results show that the image should be protected from the reasoning but read only on demand.
