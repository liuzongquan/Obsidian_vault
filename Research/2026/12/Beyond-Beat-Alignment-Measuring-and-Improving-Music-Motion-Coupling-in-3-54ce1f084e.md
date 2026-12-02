---
title: "Beyond Beat Alignment: Measuring and Improving Music-Motion Coupling in 3D Dance Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01167"
tags: ["MMC-Dance", "3D舞蹈生成", "节拍对齐"]
---

# Beyond Beat Alignment: Measuring and Improving Music-Motion Coupling in 3D Dance Generation

指出BAS指标忽略连续对应关系，提出MMC-Dance与新指标BPL、IMC，在FineDance上BPL由0.304升至0.392。

[阅读原文](https://arxiv.org/abs/2612.01167)

## 内容

arXiv:2612.01167v1 Announce Type: new
Abstract: Music-driven 3D dance generation produces increasingly realistic motion, yet music--motion alignment is judged largely by the Beat Alignment Score (BAS), which rewards motion-speed minima near discrete beats and leaves continuous correspondence unmeasured. On FineDance, real dancers even score lower on BAS than the existing models. We present MMC-Dance (Music-Motion Coupled Dance), which builds on MACE-Dance and combines attention masking with guidance learned from real SMPL dance through beat-phase-organized, part-level motion speeds. Together, these tie the dance's motion to the music's beat grid and intensity over time. We introduce two interpretable measurements: Beat-Phase Locking (BPL), which measures sustained, offset-invariant phase consistency between whole-body quantity of motion and the musical beat reference, and Intensity--Motion Coupling (IMC), which measures zero-lag correspondence between smoothed movement speed and the audio root-mean-square envelope. We validate both by showing that real dancers score significantly higher with their own music than with a tempo-matched mismatched song, whereas MACE-Dance shows no detectable original-music advantage. On FineDance, MMC-Dance improves BPL from 0.304 to 0.392 and IMC from 0.055 to 0.223 over MACE-Dance, outperforming the compared models on both metrics.
