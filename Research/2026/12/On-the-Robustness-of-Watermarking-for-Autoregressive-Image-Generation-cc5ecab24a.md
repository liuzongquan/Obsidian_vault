---
title: "On the Robustness of Watermarking for Autoregressive Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11720"
tags: ["图像水印", "自回归生成", "伪造攻击"]
---

# On the Robustness of Watermarking for Autoregressive Image Generation

研究自回归图像生成水印的可移除性与可伪造性，提出三种攻击并发现黑盒下可能失效。

[阅读原文](https://arxiv.org/abs/2604.11720)

## 内容

arXiv:2604.11720v2 Announce Type: replace-cross
Abstract: The proliferation of realistic autoregressive (AR) image generators necessitates robust methods for mitigating misinformation and filtering synthetic image content. To this end, watermarking schemes for image models embed a subtle signal at generation time, enabling downstream verification with a corresponding detector. In this work, we study the vulnerability of such watermarks to removal and forgery attacks. We evaluate existing attacks and introduce three new ones: (i) a vector-quantized regeneration attack for removal, (ii) an adversarial optimization-based attack, and (iii) a frequency injection attack. Our evaluation reveals that, depending on the scheme, either removal or forgery can be effective in black-box settings. Consequently, we find that current AR watermarking schemes may not reliably support content filtering. Specifically, we show that BitMark can be susceptible to Watermark Mimicry, a form of forgery in which authentic images are modified to imitate a generator's watermark to avoid being harvested for model training.
