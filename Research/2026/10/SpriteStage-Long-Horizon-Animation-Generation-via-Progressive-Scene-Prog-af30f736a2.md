---
title: "SpriteStage: Long Horizon Animation Generation via Progressive Scene Programming and Replay"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24869"
tags: ["SpriteStage", "长时动画", "场景编程"]
---

# SpriteStage: Long Horizon Animation Generation via Progressive Scene Programming and Replay

提出渐进式场景编程框架SpriteStage，通过迭代编排与引擎重编排生成约9.9-14.3分钟连贯动画。

[阅读原文](https://arxiv.org/abs/2610.24869)

## 内容

arXiv:2610.24869v1 Announce Type: cross
Abstract: Video generation models synthesize visual sequences from text and image inputs. Extending video generation to long animations requires actions, dialogue, camera coverage, and narrative developments to remain coordinated across scenes. Executable scene programs make these decisions available for inspection. Constructing an entire story before observing its execution can leave later scenes dependent on unrealized events. We present SpriteStage, a progressive scene programming framework that builds animation through iterative enactment and engine reorchestration. Iterative enactment generates each scene from an accepted world checkpoint and narrative snapshot, executes it on a shared spatial stage, and uses runtime and visual feedback to revise the relevant actions or story beats. The accepted outcome becomes the starting state for the next scene. Engine reorchestration maps the resulting draft to production assets and engine capabilities while retaining its events, geometry, and timing. Inspection of the assembled sequence and frozen replay carry the accepted performance into the final video. Three complete animations, ranging from approximately 9.9 to 14.3 minutes, demonstrate the framework's effectiveness in producing extended narratives through scene programming and engine execution.
