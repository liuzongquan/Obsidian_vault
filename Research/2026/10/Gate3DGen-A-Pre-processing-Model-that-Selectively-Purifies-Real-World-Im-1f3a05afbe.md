---
title: "Gate3DGen: A Pre-processing Model that Selectively Purifies Real-World Images for 3D Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31649"
tags: ["Gate3DGen", "图像净化", "单图3D生成"]
---

# Gate3DGen: A Pre-processing Model that Selectively Purifies Real-World Images for 3D Generation

提出选择性预处理模型Gate3DGen，净化退化真实图像后再做3D生成，报告网格距离较退化输入降61.5%。

[阅读原文](https://arxiv.org/abs/2610.31649)

## 内容

arXiv:2610.31649v1 Announce Type: new
Abstract: Single-image 3D generation has achieved high fidelity on curated benchmarks, yet degrades sharply on real-world images with uneven illumination, blur, and occlusions. Purifying such inputs requires deciding when to intervene and preserving the visual cues needed for 3D generation, while leaving clean inputs unchanged. We introduce Gate3DGen, a selective pre-processing model that gates image inputs to existing 3D generators without retraining them. A degradation-aware router bypasses inputs classified as clean and extracts features to guide purification of the remaining inputs. Conditioned on these features, a 3D-oriented one-step purifier purifies degraded inputs with spatial losses that encourage preservation of object identity, contours, and textural cues. To provide paired supervision, we construct a synthetic data engine that renders clean views of 3D assets and synthesises composite degradations. On the synthetic benchmark, the purifier improves image fidelity and downstream 3D geometry in only 2.3s on average, reducing TRELLIS.2 mesh distance by 61.5% relative to degraded inputs. VLM evaluation and human preferences on real photographs further support identity preservation and degradation correction. More demos and code are available at https://supra-3d.github.io/gate3dgen.
