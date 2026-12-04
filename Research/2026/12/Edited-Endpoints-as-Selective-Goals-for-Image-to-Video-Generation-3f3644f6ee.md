---
title: "Edited Endpoints as Selective Goals for Image-to-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.39179"
tags: ["EditGoal", "图生视频", "编辑掩码"]
---

# Edited Endpoints as Selective Goals for Image-to-Video Generation

EditGoal将编辑后末帧作为选择性目标，仅在编辑掩码内约束，缓解背景反转与动作抑制。

[阅读原文](https://arxiv.org/abs/2610.39179)

## 内容

arXiv:2610.39179v2 Announce Type: replace
Abstract: Given a source image and a transition prompt, image-to-video generation should produce a video that starts from the image and completes the described transition. Editing the source image and imposing the result as the video's last frame makes the target explicit and often raises completion, but constraining this whole edited endpoint also introduces late reversals of background motion, suppressed motion, and abrupt cuts across eight video models. We trace these artifacts to the unedited background that the endpoint keeps in its source layout, a spatial over-specification, and propose EditGoal, which uses the edited endpoint as a selective goal. It constrains the last frame only inside an edit mask taken from the image editor's attention and leaves the unedited background to the video model. EditGoal is training-free and works through each backbone's own way of imposing an endpoint: last-frame projection, a learned context mask, or keyframe tokens. On TC-Bench-I2V with Wan2.2, HunyuanVideo-1.5, SANA-Video, LTX-2.5, MiniMax-H3, Wan2.1-VACE, and MfM, EditGoal combines the transition completion of the full endpoint with most of the temporal quality of generation without one: it reduces background reversals and cuts under projection and recovers suppressed motion under learned conditioning, with higher VBench frame quality on five backbones and no loss on VideoScore2. With the whole last frame still constrained, swapping only the unedited background for a plausible future one also reduces the artifacts, whereas weakening the whole endpoint does not reproduce the reduction. What matters is which part of an edited endpoint constrains the future, not how strongly.
