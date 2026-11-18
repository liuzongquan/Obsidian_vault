---
title: "SpatialCast: Reading the 3D World via Cast Shadows"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22657"
tags: ["SpatialCast", "阴影推理", "空间基准"]
---

# SpatialCast: Reading the 3D World via Cast Shadows

用投影阴影构建含2.1万题的3D空间推理基准，闭源MLLM领先但仍在阴影长度与光源高度判断上薄弱。

[阅读原文](https://arxiv.org/abs/2611.22657)

## 内容

arXiv:2611.22657v1 Announce Type: new
Abstract: As multimodal large language models (MLLMs) advance toward understanding and interacting with the physical world, spatial reasoning becomes essential for understanding scene structure and anticipating the effects of physical changes. Existing spatial benchmarks have made substantial progress in evaluating spatial relations, memory, and viewpoint reasoning, but less systematically assess how models connect physical scene conditions with visual observations. We introduce SpatialCast, a benchmark that uses cast shadows to evaluate this ability. Cast shadows provide observable evidence of a 3D scene. Their image appearance depends on object geometry and pose, illumination, and viewpoint. We examine this relationship through three complementary tasks that assess scene-projection consistency, predict intervention-induced changes, and infer the physical changes behind visual transitions. The benchmark contains 21,000 synthetic questions with separate scene and geometry test partitions, complemented by 200 SpatialCast-Real questions from 20 photographed scenes. Evaluations show that closed-source MLLMs outperform general-purpose open-weight MLLMs and MLLMs designed for spatial reasoning, which remain near chance on the synthetic benchmark, while even strong closed-source models struggle with shadow-length and light-height judgments. We also use SpatialCast training data for GRPO post-training, improving open-weight MLLM performance on the benchmark. Further evaluations show improvements on several external spatial benchmarks, suggesting transfer of the learned capabilities. These experiments support SpatialCast as a controlled resource for diagnosing spatial reasoning capabilities and studying their learning and generalization.
