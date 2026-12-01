---
title: "Will It Render? Learned Attention Steering for Object Presence in Text-to-Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40949"
tags: ["AttnSteer", "注意力引导", "文生视频"]
---

# Will It Render? Learned Attention Steering for Object Presence in Text-to-Video

提出AttnSteer，从交叉注意力预测物体是否渲染并据此引导文生视频，提升物体出现准确率。

[阅读原文](https://arxiv.org/abs/2611.40949)

## 内容

arXiv:2611.40949v1 Announce Type: new
Abstract: Text-to-video diffusion models generate increasingly realistic videos, yet often fail to render all objects requested by the prompt, particularly as the number of objects grows. Improving such fine-grained adherence through training requires substantial video supervision, motivating inference-time methods that steer intermediate diffusion latents. Existing approaches typically define hand-crafted objectives over cross-attention maps, relying on indirect attention statistics rather than whether the model ultimately renders a requested object. We propose AttnSteer, a learned attention-steering model that predicts object rendering directly from intermediate cross-attention. AttnSteer is trained entirely on the generator's own trajectories using automatically obtained detector labels and contains only 37k parameters. At inference time, its predictions define differentiable objectives for steering object presence; the same framework also extends to frame-level temporal control. AttnSteer improves all-object accuracy over the strongest baseline from $51.1\%$ to $75.5\%$ on LTX-2, from $40.4\%$ to $59.9\%$ on Wan2.1, and from $56.1\%$ to $65.9\%$ on CogVideoX, and raises temporal specificity from $35.7\%$ to $52.6\%$, at comparable video quality. Project page: https://benf22.github.io/will-it-render/
