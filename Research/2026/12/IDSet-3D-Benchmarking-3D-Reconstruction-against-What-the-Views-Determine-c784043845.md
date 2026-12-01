---
title: "IDSet-3D: Benchmarking 3D Reconstruction against What the Views Determine"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40685"
tags: ["IDSet-3D", "3D重建基准", "可见性校验"]
---

# IDSet-3D: Benchmarking 3D Reconstruction against What the Views Determine

发布IDSet-3D基准，用输入视图深度导出集合值参考，检测新视角重建的可见性矛盾。

[阅读原文](https://arxiv.org/abs/2611.40685)

## 内容

arXiv:2611.40685v1 Announce Type: new
Abstract: In sparse aerial reconstruction, novel viewpoints reveal surfaces that none of the input cameras observed. Their depths remain ambiguous, but predictions can still contradict the input evidence. Standard depth thresholds can accept predictions that place a surface in space an input camera sees through, and visibility masks can omit the same errors when the true surface is hidden. We propose IDSet-3D, a benchmark that evaluates novel-view depth against a set-valued reference derived from exact, posed input-view depth maps. The benchmark comprises 138 synthetic MatrixCity windows with eight input images each. For each query ray, the reference specifies which first-hit depths the input evidence rules out, exposing contradictions even where the true endpoint is unobserved. On the primary test block, six of seven counted models place more than 10% of their answers on visibility-masked rays in certified free space at the median query, and 81-92% of these violations still pass the standard depth threshold ($\delta\_1$). Across 40 counterfactual scene pairs with equivalent input depth observations, median $\delta\_1$ on rays whose reference depths change falls from 0.22-0.33 in the original scenes to 0.00 for all seven models in the modified scenes. The same predictions receive identical evidence verdicts. The endpoint labels also support selective reconstruction. On a frozen VGGT-1B, ID-Head, a 0.35M-parameter selector, reduces evidence-violating hidden-endpoint answers by 22-37% relative to the strongest training-free gate across two test blocks, averaged over matched observed-endpoint recalls from 0.30 to 0.90.
