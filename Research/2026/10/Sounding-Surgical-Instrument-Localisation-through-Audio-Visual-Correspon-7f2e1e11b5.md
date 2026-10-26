---
title: "Sounding Surgical Instrument Localisation through Audio-Visual Correspondence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32816"
tags: ["手术器械定位", "视听对应", "弱监督"]
---

# Sounding Surgical Instrument Localisation through Audio-Visual Correspondence

用单麦克风与摄像头学习器械外观与声音对应，无需位置标注即可定位正在发声的手术器械。

[阅读原文](https://arxiv.org/abs/2610.32816)

## 内容

arXiv:2610.32816v1 Announce Type: cross
Abstract: Surgical scene understanding is a prerequisite for context-aware and intelligent systems in the operating room. Current methods rely mostly on visual data, while acoustic sensing has shown potential to provide complementary information on surgical activity. First approaches for the localisation of surgical activity relied on microphone arrays and acoustic beamforming. This work investigates whether the active instrument can be localized from a single microphone and a camera by learning the correspondence between the appearance and the sound of surgical instruments, without annotating its position. We adapt weakly supervised audio-visual localisation, which learns from the co-occurrence of image and sound, to the surgical setting. We record simulated surgical actions, sawing, drilling, and chiseling, and train the model on these recordings without any spatial annotation to produce a heatmap over the sounding tool. We extend the training objective by two terms: a silence term, which suppresses the output for silence and background noise, and a composite term, which trains the model to select the sounding one of two visible instruments. The model localizes the active instrument on an independent corpus recorded with a different camera and microphone, in which instrument positions were obtained by optical tracking. It separates tool activity from silence and background noise and can attribute sound correctly when two tools are present. Audio-visual correspondence learned from in-domain recordings connects the sound of a surgical action to the instrument that produces it, using a single microphone and a camera. This proof of concept introduces a novel paradigm that enables the detection and localisation of surgical activity without manual annotations.
