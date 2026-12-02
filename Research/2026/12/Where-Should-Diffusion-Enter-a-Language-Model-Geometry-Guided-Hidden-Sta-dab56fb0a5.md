---
title: "Where Should Diffusion Enter a Language Model? Geometry-Guided Hidden-State Replacement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14368"
tags: ["DiHAL", "扩散接口", "表示几何"]
---

# Where Should Diffusion Enter a Language Model? Geometry-Guided Hidden-State Replacement

研究连续扩散应在语言模型哪层表示运行，提出几何评分选择接口并构建DiHAL替换框架。

[阅读原文](https://arxiv.org/abs/2605.14368)

## 内容

arXiv:2605.14368v3 Announce Type: replace-cross
Abstract: Continuous diffusion language models require choosing a representation space in which denoising operates, yet it remains unclear which representations are most compatible with diffusion. We study a design question: where inside a pretrained language model should continuous diffusion operate? We formulate this as a hidden-state interface-selection problem and hypothesize that diffusion-friendly interfaces can be identified from representation geometry. We operationalize this hypothesis using three training-free geometric proxies: local compactness, global stiffness, and effective rank. Across three pretrained backbones, the resulting geometry score predicts diffusion bridgeability beyond layer depth and identifies a non-trivial interior optimum. We then instantiate DiHAL, a Locate-and-Replace framework that replaces the transformer prefix below a selected interface with conditional diffusion while retaining the pretrained suffix and LM head. Under full training, geometry-selected interfaces remain close to validation-loss oracles and outperform worst-layer controls, while the diffusion bridge outperforms a parameter-matched deterministic replacement under matched diagnostic conditions. These results suggest that the representation space in which diffusion operates should be treated as a first-class design variable for continuous diffusion in language models.
