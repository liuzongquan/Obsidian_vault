---
title: "GRAVITY: Physically Grounded Audio-Visual Object Removal"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00215"
tags: ["GRAVITY", "音视频物体移除", "IsaacWave"]
---

# GRAVITY: Physically Grounded Audio-Visual Object Removal

提出物理合理的音视频物体移除任务与IsaacWave数据集，微调LTX-2.5的GRAVITY能生成新接触及其声音。

[阅读原文](https://arxiv.org/abs/2612.00215)

## 内容

arXiv:2612.00215v1 Announce Type: new
Abstract: Removing an object from interactions changes the state of the world, and a different state leads to a different future: other objects could take new paths, contact new objects of different materials, and make new sounds. Recent video object removal methods begin to delete an object together with some of its effects: if a hand were deleted, the balloon it held would float up. However, these models fail when the removal leads to new contacts with different objects, and they do not generate the sounds of these new contacts. We introduce physically grounded audio-visual object removal, a new task that requires the edited audio and video to follow the causal consequences described in the removal instruction consistently with mechanics and acoustics. To observe how the same scene evolves from different world states, we simulate each scene with and without the target object in Isaac Sim and solve for the sound with modal synthesis and a GPU-accelerated wave solver. From these simulations, we build IsaacWave, the first dataset of its kind, with 49.6 hours of audio and video counterfactual pairs. We then train GRAVITY by fine-tuning a pretrained joint audio-video diffusion model (LTX-2.5) on IsaacWave and using two control branches to condition the model on a visual mask and an audio mask. On simulated scenes, given the same instructions, GRAVITY generates the new contacts and their sounds more faithfully than video removal, audio-visual editing, and cascaded methods, including those fine-tuned on IsaacWave. Trained only in simulation, GRAVITY generalizes what it learns to recordings of the real world. Removing an object is one of many ways to change the state of the world. We will release IsaacWave and we hope it will serve as a testbed for research on audio-visual world models.
