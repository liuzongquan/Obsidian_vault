---
title: "VSpark: Speculative Decoding for Autoregressive Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22666"
tags: ["VSpark", "投机解码", "VLA加速"]
---

# VSpark: Speculative Decoding for Autoregressive Vision-Language-Action Models

为自回归VLA设计无损投机解码，通过带噪rollout、特征对齐与延续复用，四种VLA上实现1.28至2.10倍加速。

[阅读原文](https://arxiv.org/abs/2611.22666)

## 内容

arXiv:2611.22666v1 Announce Type: new
Abstract: Our aim is to accelerate autoregressive vision-language-action models (VLAs), which generate robot actions one token at a time. Speculative decoding makes this possible: a lightweight draft model proposes several tokens at once, and the VLA verifies them in a single pass, accepting only those that match its own predictions, so decoding remains lossless. The speedup, however, is limited in robot control, where many different tokens encode nearly the same motion and a draft close to the correct action is still rejected. To address this, our approach, VSpark, is built upon three design choices: (i) rollouts collected with calibrated action noise, which expose the draft to a wider range of robot states; (ii) feature alignment, which trains the draft to match the VLA's hidden features rather than its output tokens alone; and (iii) continuation reuse, which keeps the predictions the VLA has already computed along rejected drafts as candidates for the next verification step, instead of discarding them. On four VLAs with different action tokenizers and four manipulation benchmarks, VSpark achieves 1.28x to 2.10x speedup while keeping the VLA's decoding lossless.
