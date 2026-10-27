---
title: "Diversifying Long Prompt Image Generation through Structured Prompt Embedding Space Sampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.20251"
tags: ["PromptMoG", "长提示词", "多样性塌缩"]
---

# Diversifying Long Prompt Image Generation through Structured Prompt Embedding Space Sampling

分析长提示下采样熵下降导致多样性塌缩，用高斯混合采样提示嵌入恢复生成多样性。

[阅读原文](https://arxiv.org/abs/2511.20251)

## 内容

arXiv:2511.20251v3 Announce Type: replace
Abstract: Modern text-to-image models produce impressive visual results from richly specified prompts, yet their behavior under long prompts remains insufficiently understood. In this paper, we study a practical failure mode in which accumulated semantic constraints progressively suppress output variation, causing diversity to collapse even when many visual factors remain unspecified. We show that this phenomenon appears consistently across recent generation models as prompt length increases, and provide a theoretical motivation that connects long-prompt conditioning with reduced sampling entropy in the prompt embedding space. Based on this observation, we introduce PromptMoG, a training-free approach that samples prompt embeddings from a Mixture-of-Gaussians distribution to restore generative flexibility while maintaining semantic fidelity. To support systematic evaluation, we further present LPD-Bench, a structured benchmark of long and semantically dense prompts for measuring both fidelity and diversity under compositional text conditioning. Extensive experiments on four large-scale diffusion models, including SD3.5-Large, Flux.1-Krea-Dev, CogView4, and Qwen-Image, show that PromptMoG consistently improves diversity for long-prompt image generation. The code is publicly available at https://github.com/basiclab/PromptMoG.
