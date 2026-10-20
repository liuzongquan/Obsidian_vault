---
title: "MonoPRIO: Adaptive Prior Conditioning for Unified Monocular 3D Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.14781"
tags: ["MonoPRIO", "单目3D检测", "KITTI"]
---

# MonoPRIO: Adaptive Prior Conditioning for Unified Monocular 3D Object Detection

提出MonoPRIO，通过类别感知尺寸先验与软混合路由改进单目3D检测，在KITTI与nuScenes取得对比方法中较优精度。

[阅读原文](https://arxiv.org/abs/2605.14781)

## 内容

arXiv:2605.14781v2 Announce Type: replace
Abstract: Monocular 3D object detection remains challenging because size and depth are underdetermined by single-view evidence, particularly under occlusion, truncation, and scale-depth ambiguity. Although recent methods improve depth and geometric reasoning, metric size remains unstable in unified multi-class settings, where class variability and limited visibility broaden plausible size modes. We propose MonoPRIO, a unified monocular detector that targets this bottleneck through adaptive prior conditioning in the size pathway. MonoPRIO constructs class-aware size prototypes offline, routes each decoder query to a soft mixture prior, applies uncertainty-aware log-space conditioning, and uses Cluster-Aligned Prior (CAP) regularisation on matched positives. On the KITTI test server, among the compared methods reporting all three categories, MonoPRIO achieves the highest Moderate AP for Car, Pedestrian, and Cyclist. In the car-only setting, it obtains the best 3D bounding-box AP across Easy, Moderate, and Hard among the compared methods without additional depth or LiDAR supervision, while requiring lower latency than MonoCLUE under matched measurement conditions. The frozen CLIP RN50 encoder is executed only during offline prior-bank construction and not during detector training or inference. Ablations show that simple prior baselines do not recover the full-model gain and that learned soft routing outperforms uniform and hard routing over the same visual-size bank. Routed injection provides the main improvement; CAP is complementary. MonoPRIO improves over MonoDGP on the nuScenes frontal protocol. The clearest benefits occur in low-data and partially occluded regimes, while atypical geometry or severe visibility loss can cause prior mismatch.
Code, trained models, result logs, and reproducibility material are available at https://github.com/leon-davies/MonoPRIO.
