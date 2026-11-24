---
title: "The Answer Is Not the State: Trajectory-Level Corrigibility in Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29937"
tags: ["扩散语言模型", "可修正性", "推理痕迹"]
---

# The Answer Is Not the State: Trajectory-Level Corrigibility in Diffusion Language Models

发现扩散语言模型重开答案后仍受旧推理痕迹影响，可修正性取决于保留的推理状态。

[阅读原文](https://arxiv.org/abs/2611.29937)

## 内容

arXiv:2611.29937v1 Announce Type: new
Abstract: Diffusion language models generate tokens at many positions on a shared canvas, making unfinished responses appear revisable. We find a counterexample: after the final answer is reopened, previously generated rationale can reconstruct the old decision despite newly available evidence. We isolate this effect by comparing reopening the answer alone with reopening both rationale and answer, and by exchanging rationales between paired trajectories. On a 150-question source-disjoint benchmark, reopening both regions makes decisions follow the evidence currently present--whether correct or deliberately corrupted--across Dream, LLaDA, and iLLaDA. On a new 100-question free-form short-answer evaluation, the same effect remains strong in LLaDA and iLLaDA but is negligible in Dream. Coherent transplanted rationales steer rebuilt decisions, while token-level attribution improves which positions to reopen without producing a compact repair. Corrigibility therefore depends on retained rationale state, not answer openness alone.
