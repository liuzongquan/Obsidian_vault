---
title: "Vocal-Tract Acoustics, Aerodynamics, and Overlap-and-Add Synthesis in DYNARTmo"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 64
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24490"
tags: ["DYNARTmo", "发音建模", "重叠相加合成"]
---

# Vocal-Tract Acoustics, Aerodynamics, and Overlap-and-Add Synthesis in DYNARTmo

论文扩展发音模型 DYNARTmo 的声学与气动模块，用重叠相加合成示例德语词，作者指出独立感知评测尚待完成。

[阅读原文](https://arxiv.org/abs/2610.24490)

## 内容

arXiv:2610.24490v1 Announce Type: new
Abstract: This paper presents the acoustic and aerodynamic extension of DYNARTmo, a dynamic articulatory model for visualizing and synthesizing speech production. Gestural control trajectories determine vocal-tract geometry, which is converted into an acoustic tube with nasal branching and effective lateral passages. A lumped aerodynamic network relates prescribed glottal motion and pulmonary pressure to airflow and supraglottal pressure storage. Phonatory excitation, oral friction, and glottal aspiration are synthesized as separate contributions. Frame-specific acoustic responses are combined by overlap-and-add, preserving response tails beyond individual control frames. Three German words, ``Tasse'', ``Muse'', and ``Lade'', illustrate the coordination of articulation, pressure, flow, and acoustic sources across vowels, nasals, laterals, fricatives, and plosives. The implementation has been optimized by the author primarily for sound recognizability; independent perceptual evaluation remains outstanding, and fricative-noise naturalness requires further refinement. The model provides an inspectable, articulatorily controlled production plant for future neural simulations of babbling, imitation, and early word acquisition. Further work will improve acoustic realism, reduce empirical source corrections, and extend the sensory information available to developmental learning models.
