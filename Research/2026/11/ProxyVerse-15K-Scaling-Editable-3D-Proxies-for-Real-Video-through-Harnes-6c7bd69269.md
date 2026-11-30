---
title: "ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36315"
tags: ["ProxyVerse", "可编辑3D代理", "harness蒸馏"]
---

# ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation

ProxyVerse-15K发布约1.5万真实视频及可编辑4D代理，并提出harness蒸馏构建代理到视频生成流程。

[阅读原文](https://arxiv.org/abs/2611.36315)

## 内容

arXiv:2611.36315v1 Announce Type: new
Abstract: We introduce ProxyVerse-15K, which pairs 14,923 real-video clips (112.0 hours) across driving, outdoor walking and indoor egocentric domains with frame-aligned proxies, compact 4D scenes of typed primitives, posed object and human templates, and a camera path, renderable from new views and editable object by object. To build them at scale, we propose harness distillation: on a gold subset, whose proxies are verified against the video, a strong multimodal model performs human-guided recursive self-improvement through a render-compare-diagnose-edit-verify loop, and generalizable improvements are consolidated into a harness of detectors, repairs, narrow visual questions, layer modules and templates that open models run on the remaining clips without task-specific training. In proxy-to-video, removing proxy control reduces PSNR by 3.5-5.2 dB across the three domains, and with the same proxy our multi-domain baseline has higher PSNR than a much larger commercial video model in every domain. For the new inverse video-to-proxy task, a feed-forward baseline predicts typed 3D objects and trajectories, ground and static structure from posed video; trained on automated proxies and evaluated against gold, it improves driving and outdoor object prediction over a released monocular 3D detector. Proxy edits transfer object, motion and camera changes to the generated video. We will release the videos, proxies, renderings, harness code and baselines. Project page: https://garfield-kh.github.io/ProxyVerse/
