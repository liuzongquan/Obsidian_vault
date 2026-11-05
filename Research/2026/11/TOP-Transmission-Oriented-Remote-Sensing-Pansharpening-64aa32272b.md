---
title: "TOP: Transmission-Oriented Remote Sensing Pansharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06430"
tags: ["全色锐化", "星上处理", "下行压缩"]
---

# TOP: Transmission-Oriented Remote Sensing Pansharpening

提出面向传输的全色锐化框架TOP，编码为紧凑二值潜码并星上融合，50倍压缩下融合PSNR达31.4dB。

[阅读原文](https://arxiv.org/abs/2611.06430)

## 内容

arXiv:2611.06430v1 Announce Type: cross
Abstract: Pansharpening has been extensively studied as a fundamental image fusion task in remote sensing. However, most existing methods focus on improving fusion quality under the implicit assumption that high-resolution observations have already been fully downlinked to the ground. As a result, existing models are highly vulnerable to perturbations introduced by lossy compression used for downlink transmission. To address this limitation, we present, to the best of our knowledge, the first transmission oriented pansharpening (TOP) framework, which unifies compact latent coding, onboard pansharpening, and efficient downlink transmission within a single satellite-toground pipeline. TOP encodes remote-sensing observations into a compact binary latent space, where a lightweight onboard fusion module can efficiently predict the fused binary latent code. Since only the compact fused code is downlinked, the transmission payload is substantially reduced. Overall, TOP enables low-payload downlink and lightweight onboard processing while maintaining high fusion quality under severe bandwidth constraints. Experiments across multispectral and hyperspectral settings show that TOP consistently achieves superior fusion quality at higher compression ratios than representative pansharpening methods paired with standard lossy codecs. For example, on GaoFen-2, TOP attains a fusion PSNR of 31.4 dB at a downlink compression ratio of 50x. This design also points toward transmissionoriented processing for other remote-sensing tasks. The code will be made available at https://github.com/JingZe-Liang/TOP.git.
