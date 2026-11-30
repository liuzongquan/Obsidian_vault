---
title: "CommitQuant: Commitment-Aware Quantization for Multimodal Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35760"
tags: ["CommitQuant", "量化", "扩散语言模型"]
---

# CommitQuant: Commitment-Aware Quantization for Multimodal Diffusion Language Models

论文提出CommitQuant两阶段训练后量化以保真多模态扩散语言模型的位置-词元承诺，三个模型七个基准上W4A4优于基线，LLaDA-V-8B提速1.73倍。

[阅读原文](https://arxiv.org/abs/2611.35760)

## 内容

arXiv:2611.35760v1 Announce Type: new
Abstract: Multimodal diffusion language models (MDLMs) incur substantial inference costs from long visual contexts and iterative denoising. Low-bit quantization can reduce inference costs, but its errors can alter position--token decisions (i.e., commitments), thereby changing subsequent denoising states. Loss gradients used to estimate modality sensitivity in autoregressive multimodal quantization are insufficient to guarantee the stability of these commitments. Our analysis shows that, within the same MDLM, visual-token features exhibit smaller loss-gradient magnitudes but greater quantization-induced commitment discrepancy than textual-token features. This mismatch motivates CommitQuant, a two-stage post-training quantization framework that targets full-precision (FP) commitment preservation. Our proposed method first calibrates decoder blocks using reconstruction weighted by modality-specific commitment discrepancies. To further align the predictions that drive commitments, we then jointly refine quantization parameters across blocks by minimizing KL divergence between FP and quantized token distributions at masked response positions under identical inputs. Across three MDLMs and seven benchmarks, CommitQuant outperforms evaluated W4A4 baselines on average, improving MMMU by up to 1.33 percentage points over FlatQuant and achieving a $1.73\times$ generation speedup over FP for LLaDA-V-8B on an NVIDIA A100 GPU.
