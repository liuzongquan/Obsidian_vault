---
title: "A Configurable ETC2 Encoder with Learned Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23961"
tags: ["ETC2编码", "纹理压缩", "学习搜索"]
---

# A Configurable ETC2 Encoder with Learned Search

提出可配置ETC2 CPU编码器，用规则或小网络分配搜索，最快配置快30至40倍。

[阅读原文](https://arxiv.org/abs/2610.23961)

## 内容

arXiv:2610.23961v1 Announce Type: cross
Abstract: ETC2 fixes the texture representation and bit rate, leaving the encoder to trade search time for distortion. We present a configurable CPU encoder in which rules or small neural networks allocate conventional ETC2 searches; these searches construct every encoded block. Configurations span fast-encoder output through broader mode and endpoint searches. On 64 color textures used to evaluate and select configurations, the fastest measured configurations reaching at least Google Etc2Comp's pooled REC709 PSNR at efforts 0-49.5 run 30.7-40.9 times faster. A high-quality configuration exceeds effort-100 PSNR with 64.1% less time. At equal search quotas, learned action ranking and second-search allocation jointly gain 0.124 dB over rule-based choices. At high quality, learning saves time at a small distortion cost. Outputs retain standard ETC2 storage and hardware decoding.
