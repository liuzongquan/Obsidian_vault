---
title: "Redraft, Don't Resample: When Test-Time Compute Scales in Generative 3D Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01457"
tags: ["Redraft", "测试时计算", "3D重建"]
---

# Redraft, Don't Resample: When Test-Time Compute Scales in Generative 3D Reconstruction

提出Redraft把测试时算力用于结构改写而非重采样，100个SAGE物体5cm全表面F-score从60.8升至73.0。

[阅读原文](https://arxiv.org/abs/2612.01457)

## 内容

arXiv:2612.01457v1 Announce Type: cross
Abstract: Generative 3D reconstruction completes geometry that the input never shows, from a single image of an object to a multi-view capture of a real room. Its structural errors, such as a missing leg or an extra slab, look plausible until the output is laid over the images. Language models reliably improve when they spend more inference compute to check and revise an answer, but this test-time scaling has not been studied systematically in generative 3D reconstruction. We compare resampling with selection, noise search, test-time alignment and VLM judges at matched generator calls against ground-truth geometry, on SAGE objects with SAM 3D and Hunyuan3D-2 and on SAGE and ScanNet++ rooms with GenRecon. On SAM 3D, selecting among samples saturates after a few samples. The generator's prior rarely holds a much better structure, and a VLM judge is near chance between samples, which differ mostly in small errors spread over the surface. We propose Redraft, which spends this compute on edits instead of samples. A VLM edits the generator's sparse structure, the frozen second stage decodes each edit, and the VLM reviews the result against the image before keeping it or rolling back. On 100 SAGE objects at 16 generator calls, Redraft with gpt-6-astra raises full-surface F-score at 5 cm from 60.8 to 73.0, 5.6 points above the strongest method without a VLM. The same VLM choosing among samples scores 10.5 points below Redraft, so the gain comes from the structures Redraft decodes. On 30 test rooms, including six real scans, Redraft is the only method that significantly improves on the room generator's output. The protocol and code of all compared methods will be released; interactive results and session replays are at [xr-lee.github.io/redraft-demo](https://xr-lee.github.io/redraft-demo/).
