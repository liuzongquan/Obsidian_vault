---
title: "One Latent, Many Tokens: Jointly Learning Compressed Embeddings for Efficient Language Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.33698"
tags: ["JPEG-DLM", "扩散语言模型", "2.3倍吞吐"]
---

# One Latent, Many Tokens: Jointly Learning Compressed Embeddings for Efficient Language Diffusion

联合训练压缩器、流匹配与解码模块学习压缩嵌入，OWT上吞吐约为ELF的2.3倍。

[阅读原文](https://arxiv.org/abs/2609.33698)

## 内容

arXiv:2609.33698v2 Announce Type: replace
Abstract: Most continuous diffusion language models process one latent position per token at each sampling step, making generation expensive. Two-stage methods lower the cost by reducing the latent length, but they fix the compressed embedding space before training the diffusion model. Embeddings from the fixed space can be difficult to model with diffusion and decode reliably into tokens, which limits generation quality after compression. To address this problem, we introduce JPEG-DLM (Joint-embedding Prediction for Efficient Generation with Diffusion Language Model), which jointly trains a compressor, a flow matching model and a decoding module. With joint-embedding prediction, JPEG-DLM learns compressed embeddings that are more structured, easier to model with diffusion and reliably decodable into tokens.JPEG-DLM achieves the highest throughput among recent diffusion and flow models on LM1B and OWT, with a Gen-PPL lower than most of them. At a compression rate of 0.5 on OWT, it reaches a Gen-PPL of 34.52 and approximately 2.3 times ELF's throughput. These results suggest that jointly learning compressed embeddings offers a promising path toward efficient diffusion language modeling.Code is available at https://github.com/infiniteYuanyl/JPEG-DLM.
