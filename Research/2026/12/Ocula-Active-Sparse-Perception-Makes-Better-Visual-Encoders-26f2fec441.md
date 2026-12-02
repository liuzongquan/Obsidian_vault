---
title: "Ocula: Active Sparse Perception Makes Better Visual Encoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02359"
tags: ["Ocula", "稀疏感知", "注视引导采样"]
---

# Ocula: Active Sparse Perception Makes Better Visual Encoders

提出Ocula以学习到的注视引导稀疏采样，在减少约75%视觉token下逼近稠密编码视频QA性能。

[阅读原文](https://arxiv.org/abs/2612.02359)

## 内容

arXiv:2612.02359v1 Announce Type: new
Abstract: Human vision builds a rich understanding of the world by gathering detail as we direct our gaze over time. Yet typical visual encoders that process video as uniform dense grids must trade off spatial resolution, sampling frequency, and temporal span. We explore active sparse perception, in which a visual encoder uses its own sparse observations to guide spatial sampling of the next input. Our prototype, Ocula, implements this principle through learned gaze. This gaze-guided foveated sampling preserves fine detail near the gaze and coarse coverage of the full frame under a fixed patch budget. The encoder's visual outputs form a question-independent representation reused across subsequent queries. At matched input-patch and LLM visual-token budgets, Ocula outperforms sparse uniform encoding on six of eight video QA benchmarks. On Perception Test, it scores 68.53% versus 69.05% for dense uniform encoding, with about 75% fewer input patches and LLM visual tokens. Together, these results support active sparse perception as a design principle: learned gaze helps visual encoders retain useful evidence for downstream understanding. Our project page is available at https://ocula-asp.github.io/.
