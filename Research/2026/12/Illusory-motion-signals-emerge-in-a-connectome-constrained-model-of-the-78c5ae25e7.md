---
title: "Illusory-motion signals emerge in a connectome-constrained model of the fly visual system trained on optic flow"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02908"
tags: ["果蝇视觉", "视错觉", "连接组模型"]
---

# Illusory-motion signals emerge in a connectome-constrained model of the fly visual system trained on optic flow

按果蝇连接组构建、仅用光流训练的FlyVis中出现静态错觉运动响应，并复现人类亮度依赖的反转规律。

[阅读原文](https://arxiv.org/abs/2612.02908)

## 内容

arXiv:2612.02908v1 Announce Type: cross
Abstract: Stationary patterns with repeating asymmetric luminance steps appear to move, and both humans and flies respond to them. We asked whether such responses arise in FlyVis, a recurrent network whose wiring follows the fly visual connectome and which is trained only to estimate optic flow from naturalistic video. We presented static motion illusion-like discrete design (MIDD) disks, previously used in human psychophysics, and read out the decoded flow. At initialization the direction-dependent rotational component was absent ($|A|<3\times10^{-9}$); it appeared during ordinary optic-flow training, although no MIDD was in the training set. Its direction depended on the luminance of the intermediate sector: negative for a dark gray (43 of 50 pretrained networks) and positive for a light gray (40 of 50), and the same signs appeared in 14 networks trained from scratch (12/14 and 13/14). As in human observers, the response to four-level patterns followed from the difference between responses to their three-level components (mean held-out $R^2=0.90$), and this rule held within each network even though the component responses differed between networks. The response was about three orders of magnitude smaller than that to physical rotation, varied with stimulus phase, was not restricted to MIDD patterns, and depended on the learned pairing of network and decoder. A circuit model built from the fly connectome and a generic motion task thus acquires a structured response to static patterns that shares the luminance-dependent reversal and the summation rule described for human illusory motion.
