---
title: "In-Context Learning for MIMO Turbo Receivers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.06175"
tags: ["EXT-ICLNet", "MIMO", "上下文学习"]
---

# In-Context Learning for MIMO Turbo Receivers

提出以上下文学习实现的MIMO检测网络，无需显式信道估计，低中信噪比下优于CSI基线。

[阅读原文](https://arxiv.org/abs/2505.06175)

## 内容

arXiv:2505.06175v2 Announce Type: replace-cross
Abstract: Multiple-input multiple-output (MIMO) turbo receivers iteratively exchange information between a soft-input soft-output detector and a decoder. Traditional implementations rely on pilot-based channel estimates, which can be poor in the case of short pilot sequences or mismatched channel models, resulting in significant performance degradation. To address this limitation, we introduce the EXTrinsic In-Context Learning Network (EXT-ICLNet), a Transformer-based detector that takes the pilots as in-context examples and is trained to approximate the symbol extrinsic posterior distribution given the pilots, without explicit channel estimation. EXT-ICLNet is thus compatible with existing turbo receivers, as it implements a log-domain prior skip connection, ensuring that the network learns only the extrinsic information. Numerical results for a $4\times4$ MIMO system with 16-QAM and a quantized front end show that EXT-ICLNet outperforms baselines based on explicit channel state information (CSI) estimation at low-to-medium signal-to-noise ratios (SNRs), as well as expectation-propagation (EP) baselines with perfect CSI at high SNRs. The results are further validated by comparing the extrinsic information transfer (EXIT) charts of EXT-ICLNet, a neural EP baseline, and EXT-ICLNet without skip connection, demonstrating how EXT-ICLNet provides a more favorable transfer of a priori and extrinsic information.
