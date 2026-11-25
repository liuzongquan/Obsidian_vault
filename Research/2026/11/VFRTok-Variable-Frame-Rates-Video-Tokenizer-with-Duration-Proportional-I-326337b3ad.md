---
title: "VFRTok: Variable Frame Rates Video Tokenizer with Duration-Proportional Information Assumption"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.12053"
tags: ["VFRTok", "视频分词器", "可变帧率"]
---

# VFRTok: Variable Frame Rates Video Tokenizer with Duration-Proportional Information Assumption

提出VFRTok可变帧率视频分词器，仅用1/8 token达到竞争性重建质量与更优生成保真度。

[阅读原文](https://arxiv.org/abs/2505.12053)

## 内容

arXiv:2505.12053v3 Announce Type: replace-cross
Abstract: Modern video generation frameworks based on Latent Diffusion Models suffer from inefficiencies in tokenization due to the Frame-Proportional Information Assumption. Existing tokenizers provide fixed temporal compression rates, causing the computational cost of the diffusion model to scale linearly with the frame rate. The paper proposes the Duration-Proportional Information Assumption: the upper bound on the information capacity of a video is proportional to the duration rather than the number of frames. Based on this insight, the paper introduces VFRTok, a Transformer-based video tokenizer, that enables variable frame rate encoding and decoding through asymmetric frame rate training between the encoder and decoder. Furthermore, the paper proposes Partial Rotary Position Embeddings (RoPE) to decouple position and content modeling, which groups correlated patches into unified tokens. The Partial RoPE effectively improves content-awareness, enhancing the video generation capability. Benefiting from the compact and continuous spatio-temporal representation, VFRTok achieves competitive reconstruction quality and state-of-the-art generation fidelity while using only 1/8 tokens compared to existing tokenizers. The code and weights are released at: https://github.com/KwaiVGI/VFRTok.
