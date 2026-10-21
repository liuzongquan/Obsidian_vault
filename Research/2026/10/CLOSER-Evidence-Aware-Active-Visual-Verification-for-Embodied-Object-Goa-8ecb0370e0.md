---
title: "CLOSER: Evidence-Aware Active Visual Verification for Embodied Object-Goal Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28476"
tags: ["CLOSER", "目标导航", "VLM验证"]
---

# CLOSER: Evidence-Aware Active Visual Verification for Embodied Object-Goal Navigation

CLOSER用VLM验证与主动感知闭环判断目标物体，在ObjectNav提升成功率3.6点。

[阅读原文](https://arxiv.org/abs/2610.28476)

## 内容

arXiv:2610.28476v1 Announce Type: new
Abstract: Object-goal navigation (ObjectNav) requires an embodied agent to find an instance of a specified category in an unseen environment and stop near it. The agent typically relies on an object detector but must judge online from a limited egocentric video stream, sometimes a single frame, whether a detected candidate is the target. Detectors often confidently mistake similar objects, such as a sofa for a bed, and stopping at a false positive fails the episode. Prevailing systems also approach candidates greedily, leaving them occluded or partially observed. We present CLOSER, an evidence-aware active verification framework that treats stopping as closed-loop evidence acquisition, coupling vision-language model (VLM) verification with active perception. CLOSER fine-tunes an open-source VLM to label each view of a candidate tracked across frames as target, non-target, or uncertain, selects complementary views with an embedding-based diversity gate, and fuses their per-view probabilities with a lightweight network. If the fused judgment remains uncertain, a diffusion policy drives the agent toward the candidate using only the tracked mask and depth until the decision becomes decisive. CLOSER runs locally and plugs into existing ObjectNav systems without retraining them. On Gibson and Habitat-Matterport 3D, it raises average success rate by 3.6 points and success weighted by path length by 2.0 points, showing that verifying evidence before committing improves embodied navigation.
