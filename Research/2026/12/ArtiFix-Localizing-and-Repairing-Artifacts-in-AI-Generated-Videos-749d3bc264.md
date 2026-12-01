---
title: "ArtiFix: Localizing and Repairing Artifacts in AI-Generated Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40165"
tags: ["ArtiFix", "视频伪影修复", "局部重绘"]
---

# ArtiFix: Localizing and Repairing Artifacts in AI-Generated Videos

提出ArtiFix，先定位AI视频局部伪影再条件修补，保持修复区外像素不变，感知研究排名最高。

[阅读原文](https://arxiv.org/abs/2611.40165)

## 内容

arXiv:2611.40165v1 Announce Type: new
Abstract: AI-generated videos may appear realistic, but an occasional local artifact, such as an extra finger or two, can ruin the entire result. Iteratively regenerating the entire video incurs the full generation cost and risks changing content that was already correct. We introduce ArtiFix, an automatic pipeline that repairs such artifacts from the video alone and leaves every pixel outside the repair region unchanged. A lightweight video localizer identifies the region containing the artifact, and a video inpainting model reconstructs the masked region, conditioned on the surrounding video and a reference cutout of the original object to preserve its identity. Additionally, the computational cost of artifact inpainting scales with the size of the repair region rather than the full video. We further refine this inpainter through preference tuning on its own samples, ranked by a Video Jev video realism model, improving the observer-rated repair quality without a detected loss in preservation. Because current automated metrics do not reliably capture artifact removal, we evaluate repairs through a perceptual study. Observers rank ArtiFix highest in both artifact removal and original video preservation.
