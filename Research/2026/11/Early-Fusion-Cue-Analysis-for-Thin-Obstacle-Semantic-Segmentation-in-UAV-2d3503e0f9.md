---
title: "Early-Fusion Cue Analysis for Thin-Obstacle Semantic Segmentation in UAV Navigation: A Systematic Empirical Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.09694"
tags: ["EDFNet", "早期融合", "无人机分割"]
---

# Early-Fusion Cue Analysis for Thin-Obstacle Semantic Segmentation in UAV Navigation: A Systematic Empirical Study

用模块化早期融合框架系统比较RGB、深度、边缘输入对无人机细障碍物分割的贡献，发现深度最稳定有益。

[阅读原文](https://arxiv.org/abs/2604.09694)

## 内容

arXiv:2604.09694v2 Announce Type: replace
Abstract: Thin and ultra-thin obstacles such as wires, poles, and branches remain challenging for UAV semantic segmentation because they occupy few pixels, often exhibit weak visual contrast, and are affected by severe class imbalance. Depth and edge information can complement RGB appearance with geometric and boundary cues, but their individual and combined contributions are difficult to isolate when their use is coupled with specialized fusion architectures. We present EDFNet, a modular early-fusion framework that enables controlled evaluation of these complementary inputs under a fixed input-level fusion strategy. We study RGB, RGB-D, RGB-E, and RGB-D-E on the Drone Depth and Obstacle Segmentation (DDOS) benchmark across four segmentation architectures under pretrained and non-pretrained settings, examining their performance through quantitative, class-wise, qualitative, and efficiency analyses. Results identify depth as the most consistently beneficial auxiliary input, whereas explicit edge information produces smaller and more heterogeneous effects. Incorporating edges alongside depth yields limited additional benefit, with the effect varying across architectures and obstacle categories. Architecture choice also has a larger influence on inference throughput than the addition of depth or edge channels.
