---
title: "Do You Need Text Rectification? Soft Attention Mask Embedding for Rectification-Free Scene Text Spotting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18173"
tags: ["SAME-Net", "场景文字识别", "注意力掩码"]
---

# Do You Need Text Rectification? Soft Attention Mask Embedding for Rectification-Free Scene Text Spotting

提出软注意力掩码嵌入模块SAME与SAME-Net，端到端场景文字识别无需矫正模块和字符标注，Total-Text H-mean达84.02%。

[阅读原文](https://arxiv.org/abs/2605.18173)

## 内容

arXiv:2605.18173v2 Announce Type: replace
Abstract: End-to-end scene text spotting, which unifies text detection and recognition within a single framework, has witnessed remarkable progress driven by deep learning advances. However, most existing approaches still suffer from incomplete mask proposals caused by multi-scale variation, arbitrary text shapes, and complex background interference, thereby degrading recognition accuracy. In this paper, we propose a novel Soft Attention Mask Embedding module (SAME) that leverages the global receptive field of Transformer encoders to encode high-level features and compute soft attention weights, which are then hierarchically embedded with predicted masks to generate refined text-boundary-aware masks that effectively suppress background noise. Building upon this module, we present SAME-Net, a robust end-to-end text spotting framework that requires neither character-level annotations nor auxiliary text rectification modules. Since the soft attention mechanism is fully differentiable, recognition loss gradients can be back-propagated through the SAME module to the detection branch, enabling joint optimization of detection and recognition objectives. Extensive experiments on challenging benchmarks demonstrate the effectiveness of our approach: SAME-Net achieves 84.02\% end-to-end H-mean on the arbitrarily-shaped Total-Text dataset, surpassing the previous state-of-the-art GLASS by 1.02\% in full-lexicon accuracy without additional training data, and obtains competitive 83.4\% strong-lexicon results on the multi-oriented ICDAR 2015 dataset.
