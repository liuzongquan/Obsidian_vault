---
title: "Manufactured Matches: Generative Face Restoration Inflates False Alarms in Open-Set Low-Resolution Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01644"
tags: ["人脸修复", "误报率", "低分辨率识别"]
---

# Manufactured Matches: Generative Face Restoration Inflates False Alarms in Open-Set Low-Resolution Recognition

实证生成式人脸修复在开集识别中抬高误报，图库引导的修复使陌生人被误接受频率达1%误报率的6-14倍。

[阅读原文](https://arxiv.org/abs/2612.01644)

## 内容

arXiv:2612.01644v1 Announce Type: cross
Abstract: Faces captured by surveillance cameras are small and blurry, and a common remedy before matching them against a watchlist is to sharpen them with a generative restoration model. We measure what this does in the open-set setting, where the system must also reject everyone not on the list, using frozen public face recognizers. First, sharpening does not restore identity that low resolution has erased: averaging many video frames plateaus below a single frame one resolution step higher, and single-image restoration never closes the gap. Second, blind restoration, which sharpens a face with no outside reference, lowers the true-match rate at every face size from 8 to 48 pixels and on native surveillance crops. Third, restoration steered by a gallery photo transfers that person's identity onto the restored face. A stranger on no watchlist is accepted as the steering candidate 6 to 14 times more often than the system's 1% false-alarm rate allows, with no additional real targets caught. The effect replicates across two restorers, three matchers and a realistic degradation. It needs a gallery photo sharper than the probe: it weakens as the reference loses resolution and is absent when the gallery is itself low-resolution footage. It needs no attacker, because the obvious photo to steer with is the system's own top guess, and it resists simple safeguards, because a blurry face resembles many people. In a best-case control, multi-frame super-resolution is the one enhancement that helps. Practitioners should not restore a single low-resolution face before an open-set search.
