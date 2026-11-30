---
title: "Representative Attention For Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14913"
tags: ["RPAttention", "高效注意力", "ViT"]
---

# Representative Attention For Vision Transformers

提出代表注意力RPAttention，以输入相关的紧凑代表做全局通信，复杂度为O(NM+M^2)。

[阅读原文](https://arxiv.org/abs/2605.14913)

## 内容

arXiv:2605.14913v2 Announce Type: replace
Abstract: Many efficient attention methods reduce the quadratic cost of global self-attention by using predefined spatial partitions to construct compact proxies or restrict interactions. However, these partitions can separate distant tokens with similar features and group neighboring tokens with dissimilar features. This creates a mismatch between token interactions and the feature structure of visual content. To address this mismatch, we introduce Representative Attention (RPAttention), which organizes global communication through a compact set of input-dependent representatives. A learned projection of input token features determines their contributions to each representative. RPAttention then constructs representatives by GATHERING information from ALL image tokens rather than a predefined spatial subset. The constructed representatives then INTERACT through lightweight self-attention to refine the gathered content. They DISTRIBUTE their refined content to each spatial query using attention weights computed separately from the gathering assignments. With M representatives and N spatial tokens, the complete Gather--Interact--Distribute process requires O(NM+M^2) token interactions. Experiments on image classification, object detection, instance segmentation, and semantic segmentation demonstrate strong performance across multiple backbone families and competitive results against recent efficient attention methods. Runtime measurements further show favorable scaling as input resolution increases.
