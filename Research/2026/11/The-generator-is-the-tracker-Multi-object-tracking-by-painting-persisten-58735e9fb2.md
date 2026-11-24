---
title: "The generator is the tracker: Multi-object tracking by painting persistent identity colours"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.17120"
tags: ["视频生成跟踪", "LTX-2.3", "DanceTrack"]
---

# The generator is the tracker: Multi-object tracking by painting persistent identity colours

微调22B文生视频扩散模型输出持久身份颜色图实现多目标跟踪，在DanceTrack达40.3 HOTA。

[阅读原文](https://arxiv.org/abs/2607.17120)

## 内容

arXiv:2607.17120v2 Announce Type: replace
Abstract: Multi-object tracking (MOT) is usually split into detection and association, with identity kept as external state: track buffers, motion models, appearance embeddings. We ask whether a video generator can keep that state in pixels. We fine-tune a 22B text-to-video diffusion model (LTX-2.3) with an in-context LoRA to translate an RGB clip into an ID-map clip, where every person is painted a flat, distinct colour that persists over time. Long videos are generated as chained windows, each conditioned on the cleaned tail of the previous one; a brief continuation fine-tune teaches the model to extend a given colouring, after which identity flows through the chain with no separately trained detector, motion model or association module. On the DanceTrack test server the system reaches 40.3 HOTA, to our knowledge the first entry read off a pretrained video generator. This is well below today's specialists (66-76 HOTA), but its association (AssA 44.1) exceeds every tracker of the 2020-22 benchmark suite while detection is the deficit. A 2x2 factorial on validation shows where identity comes from: neither chaining nor continuation training helps alone (16.8 and 15.9 HOTA against 18.2 for independent windows linked post hoc), but together they reach 34.8; re-linking the chain's own windows changes nothing (34.7), and motion- and appearance-based associators on the same boxes reach only 22-24 AssA against 38.3 for the colours, an ordering that holds in three sampling seeds and on SportsMOT. On 383 mined occlusion and exit events the chain re-acquires 42% of the identities it held on both sides of the gap, including gaps longer than its 49-frame context; the pre-gap colour is painted during the gap in every recovery but also in 110 of 119 failures, so carry-over is necessary but not sufficient. We offer the system as a proof of concept, not a competitive tracker. We release code and checkpoints.
