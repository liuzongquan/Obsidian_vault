---
title: "EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04747"
tags: ["EgoPVA", "第一视角基准", "精确视觉注意"]
---

# EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses

提出EgoPVA基准，用Meta Aria眼镜数据标注220段录像中的精确视觉注意事件，微调后定位准确率由67.2%升至87.2%。

[阅读原文](https://arxiv.org/abs/2612.04747)

## 内容

arXiv:2612.04747v1 Announce Type: cross
Abstract: Many everyday actions, such as inserting a key or threading a needle, succeed only if the wearer looks closely at one small target at the right moment. Existing egocentric datasets annotate actions, gaze, and intent, but none marks when and where such close looking is needed. We call these moments precise visual attention (PVA) events. EgoPVA contains 220 recordings (23.9 h): our own recordings of scripted tasks in four scenes (an office, an electrical engineering bench, a biochemistry wet lab, and a gym) and annotated recordings from Aria Everyday Activities (AEA). Each recording has synchronized egocentric video, inertial measurement unit (IMU), and gaze streams from Meta Project Aria AI glasses, and our recordings add simultaneous mobile electroencephalography (EEG). Each PVA event is annotated with its temporal boundaries and a tight bounding box around the target, whose center is the task-critical image coordinate. The benchmark has three tasks: (1) deciding, from the video clip of a candidate PVA event, whether the wearer's action requires precise visual attention; (2) localizing, in the same clip, the image coordinate of the small PVA target; and (3) classifying PVA and non-PVA intervals from EEG. We evaluate eight open-source and two closed-source vision-language models on the first two tasks. Without task-specific training, most open models fail to beat a trivial baseline that marks every clip as PVA, and they locate the target poorly; fine-tuning one on EgoPVA raises its accuracy from 67.2% to 87.2% and puts 71% of its predicted targets within 5% of the image width (26% before). We present two downstream applications of EgoPVA: implicit eye-tracking calibration for egocentric AI glasses, where each detected PVA event provides a pseudo-calibration target, and EEG-based PVA classification toward brain-computer interfaces that sense when the wearer needs precise vision.
