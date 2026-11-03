---
title: "Spend the Bits Where the Tiny Objects Are: Rate-Utility Region Coding for Aerial Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01573"
tags: ["率-效用区域编码", "小目标检测", "航拍压缩"]
---

# Spend the Bits Where the Tiny Objects Are: Rate-Utility Region Coding for Aerial Detection

论文提出率-效用区域编码RUO，按检测效用决定区域码率，小目标任务上比阈值ROI编码节省42.4%比特。

[阅读原文](https://arxiv.org/abs/2611.01573)

## 内容

arXiv:2611.01573v1 Announce Type: new
Abstract: Bandwidth-limited aerial cameras must compress their images before a remote detector can find the many tiny objects in them. Threshold-based region-of-interest (ROI) coding sends only confidently detected regions, and because tiny objects provide limited visual evidence and often score low, it can discard the regions that contain them. We propose rate-utility region coding (RUO), which sends a region when its expected detection utility justifies its measured byte cost, choosing to drop it or to send it at low or high quality with one multiplier shared across images. RUO trains no model, uses a standard image codec and decodes in a few milliseconds. On all 1,610 VisDrone-DET test-dev images, RUO uses 42.4% fewer bits than a tuned threshold-based ROI coder, averaged over their shared tiny-object average precision (AP) range. RUO also needs fewer bits for tiny objects than the AV1 Image File Format (AVIF), High Efficiency Video Coding (HEVC) and three published learned codecs, and its advantage over threshold-based ROI coding persists when the sender and receiver use different detectors. For AP over all object sizes RUO needs 25.4% more bits than the tuned ROI coder, because its allocation drops large regions first at low rates, so it suits tasks that target tiny objects. We plan to release the code.
