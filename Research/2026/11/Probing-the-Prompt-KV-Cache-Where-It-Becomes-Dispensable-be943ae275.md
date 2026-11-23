---
title: "Probing the Prompt KV Cache: Where It Becomes Dispensable"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30574"
tags: ["KV缓存", "提示缓存冗余", "吞吐提升"]
---

# Probing the Prompt KV Cache: Where It Becomes Dispensable

发现上层提示KV缓存可用空模板缓存替换，服务实现降低15.4%显存并提升吞吐13%-21%。

[阅读原文](https://arxiv.org/abs/2605.30574)

## 内容

arXiv:2605.30574v2 Announce Type: replace
Abstract: Prior KV cache compression schemes empirically demonstrate that the prompt cache can be dropped or summarised during decoding with little accuracy loss, indicating that it is partly redundant. We ask when and what kind of redundancy, i.e., at which layers, after how many decoding steps, and in what form can the prompt span KV cache be replaced without breaking the task. A controlled splice intervention swept over layers and decoding steps shows this redundancy is about form rather than content. Replacing the upper layer prompt span KV cache with KV cache from a chat template scaffold with empty user content or filler tokens recovers near clean accuracy, while zeroing the entire prompt KV collapses accuracy. The dissociation replicates across the Qwen3, Gemma 3, and Llama 3 model families of varying sizes on multiple datasets. A serving implementation of this technique reduces KV memory by $15.4\%$, supports $18\%$ more HBM-constrained concurrent requests, and improves throughput by $13$-$21\%$.
