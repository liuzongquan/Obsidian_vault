---
title: "EntroPack: Fast and Accurate Entropy-Coded Weight Compression at Arbitrary Bitrates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34185"
tags: ["EntroPack", "熵编码量化", "任意比特率"]
---

# EntroPack: Fast and Accurate Entropy-Coded Weight Compression at Arbitrary Bitrates

提出支持任意目标比特率的熵编码权值压缩器EntroPack，4比特下相对L2误差比NF4低约24%，且占用更少存储。

[阅读原文](https://arxiv.org/abs/2609.34185)

## 内容

arXiv:2609.34185v2 Announce Type: replace-cross
Abstract: Weight compression helps large neural networks fit deployment memory budgets, but common fixed-width formats offer only coarse storage choices. Entropy coding supports finer rates, yet the achieved size depends on the quantized weight distribution and coding overhead. Exploiting this flexibility requires accurate rate selection and efficient weight reconstruction for inference. We present EntroPack, an entropy-coded weight compressor that supports arbitrary target bitrates without activation calibration or fine-tuning. It combines row-normalized $E\_8$ lattice quantization with a conditional probability model of lattice coordinates. Sampled storage estimates select the quantization resolution without repeated full-stream encoding. The final coordinates are entropy-coded in independently decodable tiles, enabling fast, fused symbol decoding and numerical weight reconstruction on the GPU. EntroPack supports floating-point and integer weight containers, such as BF16, FP16, FP8, and INT8, with storage bitrate controlled independently of numerical precision. Online decoding adds latency that grows with weight count, making the method well suited to compute-intensive workloads such as diffusion denoising and Transformer prefill. Experiments demonstrate fast encoding and modest inference overhead in these settings. When compressing the linear-layer weights of the image generator Z-Image-Turbo, EntroPack achieves substantially lower weight error and higher image fidelity relative to the BF16 reference than fixed-width formats at comparable storage rates, with modest denoising-step overhead. Targeting 4 bits per parameter, it achieves about 24% lower relative $L\_2$ weight error than NF4 while using less storage. Source code is available at https://github.com/modelscope/entropack.
