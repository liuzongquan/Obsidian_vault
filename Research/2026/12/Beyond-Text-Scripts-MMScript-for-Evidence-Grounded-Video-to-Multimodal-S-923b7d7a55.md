---
title: "Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04244"
tags: ["MMScript", "视频理解", "多模态脚本"]
---

# Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation

提出视频到多模态脚本任务与MMScriptBench，训练MMScriptor生成带视觉证据与人脸场景参考的结构化脚本。

[阅读原文](https://arxiv.org/abs/2612.04244)

## 内容

arXiv:2612.04244v1 Announce Type: new
Abstract: We introduce Video-to-Multimodal-Script, a multimodal understanding task that converts narrative videos into structured scripts with visual evidence. Each script combines scenes, shots, character actions, and speaker-attributed dialogue with character and scene reference images aligned by identity and time. We build MMScriptBench, a human-verified benchmark of 849 instances from 10 works spanning short dramas, comic dramas, and feature films, totaling 24.28 hours, to evaluate content accuracy, grounding, and media evidence quality. We develop a construction pipeline that uses past-episode context and provides supervision for MMScriptor, a model for direct multimodal-script prediction. MMScriptor improves over its Seed-2.0-Lite backbone by 7.43 Overall points. With shared reference media, MMScript-conditioned reconstructions are preferred over those produced using a recent video-to-script baseline in 72.9% of pairwise comparisons. MMScript-derived supervision also improves subject fidelity and motion smoothness in video generation.
