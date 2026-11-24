---
title: "RAPID: Codec-Aware Video Decoding for Efficient Long-Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30557"
tags: ["RAPID", "长视频理解", "视频解码"]
---

# RAPID: Codec-Aware Video Decoding for Efficient Long-Video Understanding

提出RAPID利用压缩码流参考帧与随机访问点跳过解码，长视频首token时间最高加速4.9倍。

[阅读原文](https://arxiv.org/abs/2611.30557)

## 内容

arXiv:2611.30557v1 Announce Type: new
Abstract: Recent vision-language models (VLMs) can process hour-long videos, but the large number of input frames incurs substantial inference overhead. Existing approaches to efficient long-video understanding largely overlook video decoding, which can take longer than LLM prefill. We propose RAPID (Reference- and Access-Point-Informed Decoding), a codec-aware framework that exploits information embedded in compressed bitstreams to reduce both frame decoding and selection costs. RAPID consists of two components. RAPID-Dec exploits reference-frame information and random access points to skip unnecessary frames and decode the retained frames in parallel while preserving exact reconstruction of the target frames. It achieves up to a 3.7x decoding speedup over the fastest baseline on H.264/AVC videos. RAPID-Sel uses keyframes as coarse representatives of video segments, avoiding the dense candidate decoding and scoring required by existing frame selection methods. It achieves comparable accuracy with up to a 3.0x preprocessing speedup. Together, RAPID achieves a 4.9x time to first token (TTFT) speedup on hour-long videos over a state-of-the-art frame selection method using the fastest baseline decoder.
