---
title: "GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.39601"
tags: ["GroundingPI", "视觉基元", "机器人操作"]
---

# GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives

4B接地基础模型在34个基准平均73.68%，作为视觉骨干提升操作与自动驾驶表现。

[阅读原文](https://arxiv.org/abs/2609.39601)

## 内容

arXiv:2609.39601v3 Announce Type: replace-cross
Abstract: Precise grounding matters. It specifies which object is the target and where that object is, even in clutter and for tiny objects, and it has to be fast enough for closed-loop control. Yet vision-language-action (VLA) and world-action models (WAMs) take perception from general-purpose vision-language and video-generation backbones, which still fail in these settings. We introduce GroundingPI, a 4B grounding foundation model that generates points and boxes as quantized coordinates in a shared vocabulary. Training combines multimodal and spatial pretraining, supervised fine-tuning, and reinforcement learning with GRPO, using supervision from public datasets and dedicated data engines. Against 44 baselines across 34 grounding benchmarks spanning 11 perceptual capabilities, GroundingPI establishes a new state of the art, averaging 73.68%, above the larger GPT-6 Astra (71.54%). As a downstream visual backbone, GroundingPI improves performance on robotic manipulation and autonomous driving. Across RoboTwin 2.0 and RoboCasa-GR1, it outperforms all evaluated backbones in all four out-of-distribution settings, with relative gains of up to 24.8% over the strongest baseline. On RoboCasa-GR1, GroundingPI trained with 50% of the demonstrations outperforms those baselines trained with 75%. Its mean open-loop L2 error on nuScenes is 0.296 m. We systematically analyze GroundingPI's pretraining in scale and data composition. Grounding quality and downstream manipulation improve with pretraining scale, with generalization tracking perceptual gains most closely. Analyzing the data recipe across these 11 perceptual capabilities shows dense grounding's substantial benefits for both, and OCR's potential as a catalyst for perceptual learning. These results support grounding as a perceptual foundation, and dedicated perceptual pretraining as a promising direction for foundation models of physical intelligence.
