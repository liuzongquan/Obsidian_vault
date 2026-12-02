---
title: "Chain of Frames Requires Autoregressive Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00090"
tags: ["Chain of Frames", "自回归生成", "视频推理"]
---

# Chain of Frames Requires Autoregressive Generation

研究视频模型链式帧推理，发现自回归生成在长序列任务上优于联合去噪。

[阅读原文](https://arxiv.org/abs/2612.00090)

## 内容

arXiv:2612.00090v1 Announce Type: cross
Abstract: Video models are increasingly used as visual problem solvers, and their frames are often read as the steps of a solution, a chain of frames analogous to chain of thought in language models. A language model writes its chain token by token, whereas most video models denoise all frames jointly. We show that such models fall behind autoregressive ones as solutions grow longer. Both schemes apply the same network iteratively, but autoregression completes each frame or block before generating the next. We hypothesize that autoregression makes sequential tasks easier to learn by breaking them down into a sequence of simple transitions. A joint model is instead trained at every denoising step to predict the entire sequence, so it must span increasingly large jumps from the initial state to later frames, and these jumps are harder to learn than the transition from one frame to the next. We investigate this hypothesis by fine-tuning video models under both schemes on Game of Life and on logic puzzles. Adding denoising steps does not close the accuracy gap. Our results suggest that solving sequential tasks through a chain of frames requires autoregressive generation.
