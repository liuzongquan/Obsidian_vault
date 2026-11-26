---
title: "Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34402"
tags: ["Any-Rate", "多精度量化", "2比特"]
---

# Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes

提出Any-Rate嵌套多精度量化，用编码位平面在2至4比特间以半比特步长服务，2比特下保留69%的FP16精度并降低能耗。

[阅读原文](https://arxiv.org/abs/2611.34402)

## 内容

arXiv:2611.34402v1 Announce Type: cross
Abstract: Nested multi-precision quantization derives multiple precisions from a single checkpoint by reading only the leading bits of each weight, which makes it attractive for on-device deployment under varying memory and energy budgets. However, existing methods offer only integer bits, leaving large accuracy gaps between adjacent precisions and severe degradation at 2 bits. To address this, we propose Any-Rate, which serves 2-8 bits from one checkpoint, in half-bit steps over 2-4 bits. Any-Rate restricts some bit-planes to extended Hamming codewords in 8-weight blocks (0.5 bits per weight), shares one LUT per row across precisions, and encodes all precisions jointly with a separate target for each, reducing the loss from sharing bit-planes. Across four LLMs, Any-Rate achieves state-of-the-art accuracy among multi-precision methods at 2 and 3 bits, keeping 69% of FP16 accuracy at 2 bits, and is within one point of the best at 4 bits. It decodes about as fast as existing kernels, and an LPDDR energy model estimates up to 27% less energy at equal accuracy. Code is available at https://github.com/hoonki2002/Any-Rate.
