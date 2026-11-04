---
title: "Mine or Yours? Self-Other Confusion in Latent LLM Communication"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.33020"
tags: ["KV缓存共享", "自我他人混淆", "潜在通信"]
---

# Mine or Yours? Self-Other Confusion in Latent LLM Communication

两模型共享KV缓存时接收方约半数回答把对方优先级当作自己的，Qwen3与Llama在两种布局下表现不同。

[阅读原文](https://arxiv.org/abs/2610.33020)

## 内容

arXiv:2610.33020v2 Announce Type: replace-cross
Abstract: If two minds were linked, would each still know which thoughts are its own? Language models are increasingly linked in this way: instead of exchanging text, one model reads another's key-value cache. Systems that join a foreign cache to the receiver's own use one of two layouts: the cache lies over the receiver's own context, at the same token positions, or in front of it. We give two copies of one model different private priorities and link them in both layouts. With the cache over its own context, the receiver gives a fact found only in its partner's cache in every answer. Yet in about half of its answers it gives the partner's priority as its own, in both Qwen3-4B and Llama-3.1-8B: as often as a receiver that ignored whose priority was whose, although the text in the cache names its owner. With the same cache moved in front, this falls to 5% in Qwen but only to 43% in Llama, although both models nearly stop naming the partner's priority as the one they are using. Where the cache sits matters, yet neither layout in use protects both models. Fewer such errors do not mean better attribution: once the cache is moved, the receiver names the partner's priority as the partner's less often, not more, and its report of an inserted memory cannot tell the partner's cache from a copy of its own. In short, shared caches deliver content but not ownership.
