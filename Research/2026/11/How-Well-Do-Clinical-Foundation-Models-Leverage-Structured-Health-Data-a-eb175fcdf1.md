---
title: "How Well Do Clinical Foundation Models Leverage Structured Health Data and Waveforms?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36621"
tags: ["MedLLM", "ECG波形", "多模态"]
---

# How Well Do Clinical Foundation Models Leverage Structured Health Data and Waveforms?

WavEHR系统评测开源医疗大模型联合利用结构化病历与ECG/PPG波形，发现波形带来的性能增益不一致，注意力仍偏向文本。

[阅读原文](https://arxiv.org/abs/2611.36621)

## 内容

arXiv:2611.36621v1 Announce Type: new
Abstract: Multimodal Medical Large Language Models (MedLLMs) are increasingly being explored in various healthcare settings. So far, existing efforts have predominantly focused on integrating structured electronic health records (EHR) with medical imaging and text data. However, relatively little is known about the capability of such models to jointly leverage paired EHR data and physiological waveforms. This is particularly important given the broad real-world usage and availability of waveforms for diagnosis, monitoring, and risk assessment. In this work, WavEHR, we perform a systematic evaluation of open-source MedLLMs in this underexplored yet clinically relevant multimodal setting. We leverage two large-scale, publicly available patient datasets containing complementary ECG and PPG waveform modalities and examine conditional modality lift, i.e., the change in task performance when waveform inputs are added to EHR-only baselines. We find that the lift is inconsistent: open-source MedLLMs exhibit varied multimodal integration capabilities across EHR and waveform data. Further, we conduct counterfactual analyses to disentangle the contribution of the physiological information from the addition of an input modality. Additionally, through layer-wise attention analysis and linear probing of intermediate representations, we find that MedLLMs generally allocate more attention to EHR text inputs than to waveform tokens, and that waveform-directed attention does not consistently align with performance gains. Finally, we investigate multimodal in-context learning as a training-free adaptation strategy and find that a few labeled waveform-EHR examples can improve multimodal performance. Overall, WavEHR provides a systematic characterization of MedLLMs' ability to jointly leverage EHR data and waveforms, highlighting limitations and identifying opportunities for better multimodal learning.
