---
title: "Tell Model Where to Look: Mitigating Hallucinations in MLLMs by Vision-Guided Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.20032"
tags: ["VGA", "多模态幻觉", "视觉引导注意力"]
---

# Tell Model Where to Look: Mitigating Hallucinations in MLLMs by Vision-Guided Attention

提出免训练的视觉引导注意力方法VGA，构建精确视觉定位并动态抑制已描述区域，在多幻觉基准达SOTA。

[阅读原文](https://arxiv.org/abs/2511.20032)

## 内容

arXiv:2511.20032v4 Announce Type: replace
Abstract: Visual attention serves as the primary mechanism through which MLLMs interpret visual information; however, its limited localization capability often leads to hallucinations. We observe that although MLLMs can accurately extract visual semantics from visual tokens, they fail to fully leverage this advantage during subsequent inference. To address this limitation, we propose Vision-Guided Attention (VGA), a training-free method that first constructs precise visual grounding by exploiting the semantic content of visual tokens, and then uses this grounding to guide the model's focus toward relevant visual regions. In image captioning, VGA further refines this guidance dynamically during generation by suppressing regions that have already been described. In VGA, each token undergoes only a single forward pass, introducing a negligible latency overhead. In addition, VGA is fully compatible with efficient attention implementations such as FlashAttention. Extensive experiments across diverse MLLMs and multiple hallucination benchmarks demonstrate that VGA achieves state-of-the-art dehallucination performance. Further analysis confirms that explicit visual guidance plays a crucial role in enhancing the visual understanding capabilities of MLLMs.
