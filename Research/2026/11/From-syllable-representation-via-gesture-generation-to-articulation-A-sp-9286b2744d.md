---
title: "From syllable representation via gesture generation to articulation: A spiking neural model"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 60
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22499"
tags: ["脉冲神经网络", "发音手势", "音节振荡器"]
---

# From syllable representation via gesture generation to articulation: A spiking neural model

提出基于神经工程框架的脉冲神经网络模型，由音节振荡器驱动发音手势与发音轨迹生成。

[阅读原文](https://arxiv.org/abs/2611.22499)

## 内容

arXiv:2611.22499v2 Announce Type: replace
Abstract: Speech production requires a transformation from phonological representations into coordinated vocal-tract movements. This paper presents a spiking neural sensorimotor model within the Neural Engineering Framework and Semantic Pointer Architecture. Each syllable occurrence has a neural oscillator whose evolving phase coordinates its gestures and initiates the next syllable. Phase-dependent commands recruit separate neural populations for vocalic, oral-constriction, velopharyngeal, and glottal actions (gestures). Neural ramp integrators shape the rise and fall of gesture activation. Together with articulatory targets, these trajectories determine the extent and time course of articulatory movements. Opponent neural populations provide control signals to a geometric articulatory model.
Thirty reference recordings cover an input corpus of eight lexical words, an alternative realization of one word, a syllable sequence, and isolated syllables. Two additional paired simulation subcorpora of sixty runs each, covering two words and one syllable sequence, assess activation reliability across neural realizations. Adjusting gesture command amplitudes increased successful realizations from 57/60 to 60/60 under the specified criteria, with ramp rate factors held constant.
The model demonstrates how neural oscillator and ramp dynamics generate articulatory timing under specified phasing rules. It complements a preceding mental-lexicon model through an ordered syllable interface. Continuous online execution across all components and connection to the acoustic extension remain further integration steps. Accessible code and synchronized visualization support inspection of the neural activation trajectories and resulting vocal-tract movements.
