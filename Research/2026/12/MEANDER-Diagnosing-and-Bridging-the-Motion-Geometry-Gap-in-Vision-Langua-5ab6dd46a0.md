---
title: "MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02737"
tags: ["MEANDER", "运动几何", "MapMaker"]
---

# MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models

提出MEANDER基准揭示VLM依赖2D线索，MapMaker前端在多个基准平均提升6.8个百分点。

[阅读原文](https://arxiv.org/abs/2612.02737)

## 内容

arXiv:2612.02737v1 Announce Type: cross
Abstract: Can vision-language models (VLMs) reason about 3D motion trajectories across viewpoints, or do they mainly rely on 2D image-plane cues and appearance shortcuts? To investigate this motion-geometry gap, we introduce MEANDER (Motion Equivalence under Appearance, Novel-view, Domain, Ego/exo, and Rendering shifts), a scalable pipeline rendering human trajectories from synchronized third-person, egocentric, and moving cameras across distinct environments. We construct MEANDER-bench (12K QA pairs across synthetic videos and real Ego-Exo4D videos) and MEANDER-data (120K labeled videos). Evaluating 19 open-source and proprietary VLMs reveals a stark divide: frontier models handle appearance shifts (>97% accuracy) yet drop sharply under camera and ego-exo viewpoint changes, while open models (4B-30B) fall to or below chance, and all models favor screen-space over egocentric descriptions. To bridge this motion-geometry understanding gap, we propose MapMaker, a modular front-end combining geometric vision tools and two lightweight probes to reconstruct ground-plane, image-plane, or camera ego-motion as structured text maps. Plugged zero-shot into nine frozen VLMs, MapMaker significantly improves average accuracy by 6.8p on MEANDER and 5.8p across six external motion, navigation, and driving benchmarks. LoRA finetuning further raises MEANDER accuracy by 6.8-12.7 points over zero-shot maps. Code and data will be shared upon release.
