---
title: "[New Blog] The Illusion of Silos: Connecting Ideas Across the ML Stack"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-02T11:28:00+08:00"
link: "https://discuss.huggingface.co/t/new-blog-the-illusion-of-silos-connecting-ideas-across-the-ml-stack/191320"
tags: ["MoE路由", "all_to_all", "系统瓶颈"]
---

# [New Blog] The Illusion of Silos: Connecting Ideas Across the ML Stack

技术博客指出MoE路由、稀疏内存查找与分布式矩阵优化器共享all_to_all通信及主机-设备边界问题。

[阅读原文](https://discuss.huggingface.co/t/new-blog-the-illusion-of-silos-connecting-ideas-across-the-ml-stack/191320)

## 内容

Hi everyone!

I just published a new technical article:

**[The Illusion of Silos: Why MoE Routing, Sparse Memory, and Matrix Optimizers Are the Same Systems Problem](https://huggingface.co/blog/bird-of-paradise/the-illusion-of-silos-1)**

One thing I’ve been noticing while working across [OLMo-core](https://allenai.org/blog/olmocore3), [DeepSeek’s Engram](https://github.com/deepseek-ai/Engram), and distributed matrix optimizers like [Dion3](https://arxiv.org/html/2608.11612#S6) is how often seemingly unrelated ML components run into the same underlying systems problems.

In this article, I explore two recurring patterns:

* **The universal `all_to_all` problem:** How MoE routing, sparse memory lookups, and distributed matrix optimizers all rely on cross-rank communication, despite moving very different payloads.
* **The host-device boundary:** Why keeping small pieces of control metadata GPU-resident can eliminate synchronization bottlenecks, and why sometimes deliberately moving data back to CPU memory is the better trade-off.

The examples draw on OLMo-core 3, NVIDIA NCCL-EP, DeepSeek Engram, and my own experience integrating Dion3 into OLMo-core.

I hope this offers a useful perspective on finding common systems patterns across different parts of the ML stack.

Would love to hear what others think! What other seemingly unrelated components have you found to share the same underlying systems bottlenecks?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/new-blog-the-illusion-of-silos-connecting-ideas-across-the-ml-stack/191320)
