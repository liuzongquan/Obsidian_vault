---
title: "BRDFusion: Physics Meets Generation for Urban Scene Inverse Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17049"
tags: ["BRDFusion", "逆向渲染", "城市场景"]
---

# BRDFusion: Physics Meets Generation for Urban Scene Inverse Rendering

将物理渲染与视频扩散互补结合，实现城市驾驶场景的逆向渲染与重光照，PSNR提升2.8dB。

[阅读原文](https://arxiv.org/abs/2606.17049)

## 内容

arXiv:2606.17049v2 Announce Type: replace
Abstract: Inverse rendering recovers the geometry, materials, and lighting of urban scenes from driving videos, so that simulators can relight them. Physically-based rendering (PBR) controls lighting explicitly, but inherits the artifacts of imperfect reconstructions. Generative video models render realistic frames, but cannot place explicit lights, such as headlights, and are inconsistent across clips. Our key insight is that these failures are complementary: a PBR rendering of a persistent 3D scene can anchor a generative model, which then only needs to remove artifacts rather than invent the lighting. BRDFusion applies this anchoring in both directions. In forward rendering, a video diffusion model refines the noised PBR video, so the lighting comes from physics and the realism from generation. In inverse rendering, the same refinement turns material maps rendered from the 3D scene into clean, temporally consistent priors, and PBR recovers the HDR lighting. On synthetic scenes, BRDFusion improves novel-view relighting PSNR by 2.8 dB over the strongest baseline. On real driving videos, it relights scenes, adds local lights, and inserts dynamic objects. Project page: https://shigon255.github.io/brdfusion-page/
