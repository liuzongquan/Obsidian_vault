---
title: "Can LLMs Recover Visual Evidence Lost to Token Compression?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40030"
tags: ["视觉token压缩", "权重编辑", "证据恢复"]
---

# Can LLMs Recover Visual Evidence Lost to Token Compression?

在固定token数下分析LLM权重编辑能否修复视觉token压缩造成的证据丢失，提出受控协议。

[阅读原文](https://arxiv.org/abs/2611.40030)

## 内容

arXiv:2611.40030v1 Announce Type: new
Abstract: Visual token compression can remove small details or make surviving evidence difficult for a language decoder to use. Recent weight-space programming results motivate asking whether an LLM can repair such failures by editing a compressed model. We formulate this question at a fixed token count and distinguish edits before the visual bottleneck from edits downstream of an unchanged representation. For identical compressed inputs and the same question, downstream editing cannot give different answers to two images that the bottleneck has made indistinguishable. Upstream editing can change this equivalence relation while preserving token count. We specify a restricted weight-editing protocol, paired held-out evaluation, and controls for edit location, magnitude, and increased visual capacity. A reanalysis of published Adaptive-VoCo results motivates these controls: its normalized advantage over a reproduced one-token baseline is strongly influenced by ScienceQA-Image and uses a variable one-to-four-token budget. These results characterize the starting compression problem. The effectiveness of the proposed LLM-guided repairs remains an empirical question requiring frozen candidate edits and new held-out evaluations.
