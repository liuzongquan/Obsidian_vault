---
title: "Fractional Rotation, Full Potential? Investigating Performance and Convergence of Partial RoPE"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.11611"
tags: ["Partial RoPE", "位置编码", "内存节省"]
---

# Fractional Rotation, Full Potential? Investigating Performance and Convergence of Partial RoPE

研究部分RoPE，发现仅对约10%维度应用RoPE即可匹配全量RoPE收敛，长上下文内存节省达10倍。

[阅读原文](https://arxiv.org/abs/2603.11611)

## 内容

arXiv:2603.11611v2 Announce Type: replace-cross
Abstract: Rotary Positional Embedding (RoPE) is widely used in transformers to encode relative positional information, yet the effect of applying RoPE to only a subset of hidden dimensions remains underexplored. This design choice can substantially reduce memory usage, especially at long context lengths. We show that partial RoPE achieves up to 10$\times$ memory savings over standard RoPE cache while maintaining comparable final loss. We systematically study its impact on training dynamics and convergence across architectures, model sizes, sequence lengths, and datasets. Our results reveal that: (1) applying RoPE to only a small fraction of dimensions (around 10\%) matches the convergence of full RoPE; (2) these trends remain consistent across settings; and (3) NoPE (No Positional Encoding) can produce loss spikes, which are mitigated by minimal RoPE usage or QK-Norm application. Overall, our findings highlight partial RoPE as an effective trade-off between efficiency and stability.
