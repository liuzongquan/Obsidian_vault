---
title: "RepFusion: Leveraging Multimodal Priors for Denoising in Representation Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.14700"
tags: ["RepFusion", "MLLM先验", "扩散Transformer"]
---

# RepFusion: Leveraging Multimodal Priors for Denoising in Representation Space

复用多模态大模型作为噪声表示编码器，为扩散Transformer提供条件信号，同预算下优于新初始化去噪器。

[阅读原文](https://arxiv.org/abs/2606.14700)

## 内容

arXiv:2606.14700v2 Announce Type: replace
Abstract: Large language models (LLMs) are widely used in text-to-image (T2I) systems, but they are typically limited to text encoding, while denoising is handled by newly trained generative backbones. The emergence of representation autoencoders (RAEs) shifts the generation target toward semantically structured visual representations, creating a latent space that is more compatible with pretrained LLM priors. Inspired by multimodal LLMs (MLLMs), where an MLP projector is sufficient to align clean visual representations with a pretrained LLM, we repurpose the MLLM itself as a noisy representation encoder, extending this mechanism from clean to noisy inputs. We present RepFusion, which uses the resulting MLLM outputs as the conditioning signal for a diffusion transformer. In controlled comparisons at similar inference budgets, RepFusion outperforms baselines that devote comparable capacity to newly initialized denoisers. Reusing MLLM outputs across denoising steps further accelerates inference while retaining performance comparable to per-step MLLM recomputation. These results demonstrate that MLLMs provide strong priors for denoising visual representations.
