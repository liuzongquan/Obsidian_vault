---
title: "USB Gym: A Gymnasium Testbed for Closed-Loop Ultrasound View Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08352"
tags: ["USB Gym", "超声引导", "闭环基准"]
---

# USB Gym: A Gymnasium Testbed for Closed-Loop Ultrasound View Matching

构建可替换组件的超声探头视图匹配测试床，评测20种已发表方法在60段病例上的闭环引导表现。

[阅读原文](https://arxiv.org/abs/2611.08352)

## 内容

arXiv:2611.08352v2 Announce Type: replace
Abstract: Our main goal is ultrasound guidance: moving a probe until its image matches a target view. Published methods for each part of a guide are evaluated in separate simulators, so we asked whether these methods, combined into one guide, are good enough. We built USB Gym, a testbed with six replaceable parts in two groups. Its standard engine (anatomy, renderer and a network drawing organ textures from tissue labels) simulates ultrasound from public patient computed tomography and was held fixed. Its guide (organ segmenter, controller and reward) received 20 published methods, each run on the same 60 episodes of six held-out patients. In each guide part, a published method was used instead of ours only if detectably better on these patients. The better of this combination and our original guide on 20 new scans is the benchmark baseline. A pose oracle, reading the exact probe pose available only in simulation, set the reference. The results are exploratory. On these scans, the benchmark baseline ended 13.7 mm from the target view, from an average start of 16.0 mm, 16% of the progress of the pose oracle, at 1.5 mm. It is our guide with an image-similarity reward, structural similarity, the only published method that was slightly but detectably better among the results known when the combination was fixed. Combining untuned published methods with ours did not guide the probe near the target view, and the task remains under-explored. The testbed accepts new methods; no guide was tested on hardware.
