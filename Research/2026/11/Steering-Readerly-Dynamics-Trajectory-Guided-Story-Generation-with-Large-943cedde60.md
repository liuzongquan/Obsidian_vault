---
title: "Steering Readerly Dynamics: Trajectory-Guided Story Generation with Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00469"
tags: ["读者动态", "轨迹引导", "故事生成"]
---

# Steering Readerly Dynamics: Trajectory-Guided Story Generation with Large Language Models

训练小模型预测读者反应的低维轨迹，再用大模型按轨迹生成故事，轨迹保真度提升12%-35%。

[阅读原文](https://arxiv.org/abs/2611.00469)

## 内容

arXiv:2611.00469v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used to generate stories, but these stories struggle to reproduce engaging readerly dynamics, the evolving reader responses that shape narrative experience. To address this challenge, we propose a framework that learns readerly dynamics from high-quality human-written stories and uses them to guide story generation. Instead of directly modeling high-dimensional story content, we train a small LLM to predict future reader responses as low-dimensional trajectories. We then leverage the strong instruction-following capability of a larger, off-the-shelf writer LLM to generate story segments that follow these predicted trajectories within a given story setting. Our framework improves trajectory-based fidelity to human-written stories by 12%-35% while largely preserving story coherence.
