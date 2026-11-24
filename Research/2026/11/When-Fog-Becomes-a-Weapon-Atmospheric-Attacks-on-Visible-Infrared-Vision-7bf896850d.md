---
title: "When Fog Becomes a Weapon: Atmospheric Attacks on Visible-Infrared Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28592"
tags: ["雾攻击", "可见光红外", "VLM鲁棒性"]
---

# When Fog Becomes a Weapon: Atmospheric Attacks on Visible-Infrared Vision-Language Models

提出零梯度雾操纵攻击，用共享3D雾态同时破坏可见光与热红外VLM语义。

[阅读原文](https://arxiv.org/abs/2611.28592)

## 内容

arXiv:2611.28592v1 Announce Type: new
Abstract: Existing adversarial attacks on vision-language models (VLMs) and cross-spectral perception primarily rely on conspicuous, unnatural artifacts, such as vivid adversarial patches or active light beams, that lack physical stealthiness, whereas prior weather attacks largely overlook how one atmosphere simultaneously affects heterogeneous sensors. This raises a key scientific question: can a purely natural, shared fog environment simultaneously disrupt complementary visible and thermal infrared cues without artificial surface modifications? We introduce Fog Manipulation Attack (FMA), a zero-gradient attack that optimizes a common 3D fog state to induce simultaneous semantic failures in visible-infrared VLMs. FMA links shared, depth- and layer-aware atmospheric propagation along scene paths with band-specific imaging physics---visible airlight scattering and thermal path radiance---allowing one realistic fog state to erode both modalities' distinct cues. Experiments show that FMA more than doubles simultaneous failure rates over fidelity-matched random fog, transfers to captioning and VQA, and removes cross-modal compensation, where restoring a clean companion view recovers 64%--74% of lost dual-input VQA answers.
