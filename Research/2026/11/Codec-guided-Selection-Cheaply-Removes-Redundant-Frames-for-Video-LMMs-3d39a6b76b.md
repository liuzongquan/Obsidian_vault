---
title: "Codec-guided Selection Cheaply Removes Redundant Frames for Video LMMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36681"
tags: ["CodecSelect", "视频LMM", "帧选择"]
---

# Codec-guided Selection Cheaply Removes Redundant Frames for Video LMMs

CodecSelect在解码时用码流残差能量和块内比例选帧，保留64%帧并降低36%查询延迟。

[阅读原文](https://arxiv.org/abs/2611.36681)

## 内容

arXiv:2611.36681v1 Announce Type: new
Abstract: For temporal reasoning over videos, Large Multimodal Models (LMMs) commonly rely on dense sampling at a fixed frame rate. Consecutive frames are often nearly identical, yet each sampled frame adds visual tokens that the LMM must encode and attend to. While embedding-based selectors drop these redundant frames, they must first process every candidate frame with a vision backbone, reducing or even undoing the time saved in the LMM. In this work, we posit that selection should take place before the LMM or any other model processes the video, i.e., at decoding time. We propose CodecSelect, a training-free method that exploits, during decoding, two signals already stored in the compressed bitstream: residual energy and intra-block ratio. Used as proxies for visual novelty, they mark the changes the encoder already found, so CodecSelect keeps more frames where the content changes and fewer where it is static. This costs under 1.5% of the total time per query. Across four LMMs and three temporal reasoning benchmarks, CodecSelect matches the accuracy of dense sampling while keeping 64% of the frames and reducing latency per query by 36%. On two long-video benchmarks, where embedding-based selectors are slower than dense sampling, it answers 14 to 16% faster with comparable accuracy.
