---
title: "Gaze Graphs: A Scene-Level Representation of Visual Attention in the Operating Room"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28901"
tags: ["Gaze Graphs", "手术室", "视线图谱"]
---

# Gaze Graphs: A Scene-Level Representation of Visual Attention in the Operating Room

构建EgoExOR-Gaze基准并提出仅用外视角估计3D注视目标与关注实体的视线图方法，提升手术动作识别与场景图生成。

[阅读原文](https://arxiv.org/abs/2611.28901)

## 内容

arXiv:2611.28901v1 Announce Type: new
Abstract: Purpose: Analyzing clinicians' visual attention from exocentric camera views can support surgical scene understanding without requiring wearable eye trackers. However, existing gaze-following research in the operating room (OR) estimates only 2D gaze locations without identifying attended scene entities or localizing gaze targets in 3D space. In this work, we investigate gaze graphs as a scene-level representation of visual attention that connects clinicians to attended scene entities, and evaluate their utility for fine-grained surgical action recognition and semantic scene graph (SSG) generation. Methods: We extend the public EgoExOR dataset with gaze annotations to create EgoExOR-Gaze, the first benchmark for multi-view gaze graph generation in the OR. We propose a novel architecture that jointly estimates 3D gaze targets and predicts attended entities using only exocentric camera views. Specifically, our approach exploits 3D gaze geometry to sample local visual features across multiple views for attended entity prediction. We further utilize predicted gaze graphs for fine-grained surgical action recognition and SSG generation. Results: For gaze graph generation, our model outperforms both exocentric-only and combined exocentric-egocentric baselines. For surgical action recognition, our model incorporating predicted gaze graphs outperforms both exocentric and egocentric baselines across all evaluated metrics, with particularly strong gains in temporal metrics. For SSG generation, incorporating gaze graphs improves macro-F1 from 0.42 to 0.52 compared to exocentric inputs alone, although performance remains below that achieved with egocentric inputs. Conclusion: Our results demonstrate the value of gaze graphs for surgical action recognition and SSG generation, highlighting the importance of explicitly modeling scene-level visual attention even when egocentric views are unavailable.
