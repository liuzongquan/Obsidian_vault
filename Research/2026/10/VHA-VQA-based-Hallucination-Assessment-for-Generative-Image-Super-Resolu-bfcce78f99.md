---
title: "VHA: VQA-based Hallucination Assessment for Generative Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25770"
tags: ["VHA", "超分幻觉评估", "VQA"]
---

# VHA: VQA-based Hallucination Assessment for Generative Image Super-Resolution

论文提出基于双向VQA的超分幻觉评估方法VHA及轻量版VHA+，并构建VHA-bench，与人工判断高度相关。

[阅读原文](https://arxiv.org/abs/2610.25770)

## 内容

arXiv:2610.25770v1 Announce Type: new
Abstract: Generative image super-resolution produces visually realistic high-resolution images, but may also introduce hallucinations by adding unsupported content or altering existing details. Because existing super-resolution metrics fail to measure whether generated details remain grounded in the reference image, we present a hallucination assessment technique based on bidirectional visual question answering (VQA), which we term VQA-based Hallucination Assessment (VHA). The proposed approach uses a vision-language model (VLM) to determine whether the semantic content and low-level visual evidence in a super-resolved image are supported by its ground-truth counterpart. To this end, it constructs question--answer pairs from each image and evaluates them on both images. Discrepancies between the resulting scores in both directions reveal missing or altered ground-truth information and unsupported additions. However, obtaining these scores requires computationally expensive VLM inference. We therefore develop VHA+, a learned, lightweight model that directly predicts VHA scores from ground-truth and super-resolved image pairs. We construct a hallucination benchmark, VHA-bench, through a human study and show that both VHA and VHA+ correlate highly with human judgments of hallucination. The code, benchmark, and model weights are available at https://github.com/dhryougit/Hallucination-Assessment
