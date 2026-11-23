---
title: "Solar-Conditioned Flow Matching for Multitemporal Aerial Visible-to-Infrared Image Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27501"
tags: ["Solar-Flow", "流匹配", "可见光转红外"]
---

# Solar-Conditioned Flow Matching for Multitemporal Aerial Visible-to-Infrared Image Translation

提出Solar-Flow，用太阳高度与热相位钟等物理条件调制流匹配模型，实现单张航拍可见光图的多时段红外图像生成。

[阅读原文](https://arxiv.org/abs/2611.27501)

## 内容

arXiv:2611.27501v1 Announce Type: new
Abstract: Aerial visible-to-infrared (V2IR) image translation provides scalable thermal data across the full diurnal cycle. However, existing methods predominantly learn a static mapping within narrow acquisition windows. As the thermal state evolves throughout the day, a single visible image may correspond to multiple plausible IR appearances, making V2IR translation an inherently multitemporal task. This letter proposes solar-conditioned latent flow matching (Solar-Flow), which upgrades aerial V2IR translation from static mapping to multitemporal generation. First, we design three computable physical factors, namely the solar elevation, the thermal phase clock (TPC), and the flight altitude. The TPC counts the elapsed heating and cooling hours on a continuous 24-hour axis anchored at sunrise, so the thermal state stays well defined even at hours without training samples. Second, we inject the condition into every Transformer block of a pretrained flow matching generator through adaptive layer normalization. This design preserves translation fidelity and enables multitemporal generation. Finally, we construct a paired aerial V2IR dataset covering 14 hour groups. Solar-Flow achieves multitemporal generation on this dataset, where a single visible image is translated into plausible IR images at multiple times of day, even at hours that were never seen in training.
