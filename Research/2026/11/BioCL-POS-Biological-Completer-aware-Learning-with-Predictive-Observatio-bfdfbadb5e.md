---
title: "BioCL-POS: Biological Completer-aware Learning with Predictive Observation Selection - A Wild Ginseng Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27316"
tags: ["野山参", "点云补全", "观测选择"]
---

# BioCL-POS: Biological Completer-aware Learning with Predictive Observation Selection - A Wild Ginseng Study

提出选择观测子集的BioCL-POS，在人参与树木数据上以冻结补全器获得更低重建误差。

[阅读原文](https://arxiv.org/abs/2611.27316)

## 内容

arXiv:2611.27316v1 Announce Type: new
Abstract: Growers and traders rely on root morphology to assess wild ginseng, yet breakage can obscure important structural traits. We study point cloud completion to provide geometric references for morphological analysis. Does providing more observed points always improve 3D completion? We test whether selected subsets improve recovery of the original missing region while keeping the pretrained completer fixed. We introduce BioCL-POS, an external selector that predicts how the completer responds to candidate inputs. For each candidate, we predict the displacement and distance from shared spatial locations to the nearest points in its completion. We use these spatial responses to estimate recovery quality and supervise them with measurements from actual completions. At inference, we select an input from the observed geometry and run the completer once. We evaluate four frozen completers on controlled gaps in ginseng and tree data at 5%,10%, and 20% omission, and examine 30% omission on ginseng. At 5--20% omission, we outperform full-input completion and all five alternative selectors on both datasets with all four completers. We achieve lower mean reconstruction error and higher mean F-score and coverage. We thus show that selecting observations can improve geometric recovery without retraining the completer, providing more accurate geometric references for subsequent morphological analysis.
