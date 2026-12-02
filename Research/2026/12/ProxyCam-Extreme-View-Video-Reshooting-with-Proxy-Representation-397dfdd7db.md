---
title: "ProxyCam: Extreme-View Video Reshooting with Proxy Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00794"
tags: ["ProxyCam", "极端视角", "视频重拍"]
---

# ProxyCam: Extreme-View Video Reshooting with Proxy Representation

ProxyCam用多模态大模型从源视频构建粗略3D代理并沿目标轨迹渲染，微调视频模型实现极端视角视频重拍。

[阅读原文](https://arxiv.org/abs/2612.00794)

## 内容

arXiv:2612.00794v1 Announce Type: new
Abstract: We propose ProxyCam, a proxy-conditioned framework for video reshooting under extreme viewpoint changes. This requires accurately inferring how scene content appears from a new viewpoint and synthesizing previously unseen regions while preserving consistency with the source video. Existing camera-conditioned methods struggle to infer target-view structure from ambiguous geometric cues, while reconstruction-based methods provide insufficient guidance in regions missing from the recovered geometry. We find that coarse proxies composed of basic 3D primitives provide sufficient structural and motion guidance to reposition source content in target views and consistently synthesize previously unseen regions, without requiring detailed scene reconstruction. We use an off-the-shelf multimodal large language model to construct animated proxies from the source video, and render them along the source and target camera trajectories. To support training, we construct a proxy dataset pairing source and target proxy videos with their corresponding videos. We then fine-tune a pretrained video model with LoRA on this dataset to establish associations between source content and target views, even under extreme viewpoint changes. Extensive experiments demonstrate that ProxyCam generates faithful extreme-view videos with significantly more accurate camera control than existing methods. We further analyze how proxy simplification and perturbation affect camera control, and demonstrate how proxy completion controls the content of newly revealed regions.
