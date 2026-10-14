---
title: "WorldFact-Bench: Beyond Image-Internal Plausibility to Image-World Consistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11184"
tags: ["WorldFact-Bench", "图像事实一致性", "PERSIST-Agent"]
---

# WorldFact-Bench: Beyond Image-Internal Plausibility to Image-World Consistency

提出图像与世界事实一致性基准，并用持久状态验证智能体提升配对准确率。

[阅读原文](https://arxiv.org/abs/2610.11184)

## 内容

arXiv:2610.11184v2 Announce Type: replace
Abstract: Advances in image generation have made visual authenticity increasingly difficult to assess. Although image forensics now examines both generation artifacts and higher-level visual inconsistencies, a plausible image can still contradict real-world facts or rules. We introduce WorldFact-Bench to evaluate image-world consistency from a single image, without a predefined claim or verification target. The benchmark contains 1,274 source-aligned real-fake pairs across four verification regimes and ten semantic domains. Each pair introduces a specific, evidence-supported factual conflict while seeking to preserve non-target content and visual plausibility. Images are evaluated independently, and pair accuracy requires both members of a pair to be classified correctly. We further propose PERSIST-Agent, which organizes iterative verification around a persistent state linking candidate facts, visual observations, evidence, and verification statuses. This state guides subsequent inspection and retrieval while retaining unresolved candidates. With backbone weights fixed, harness self-optimization refines the agent's prompts and execution rules through validation feedback. Experiments reveal strong label biases in several detectors and uneven gains from retrieval. On the evaluated 8B backbones, PERSIST-Agent improves pair accuracy over both direct judgment and retrieval-augmented baselines, while ablations support the role of persistent verification state. These findings highlight the value of state-guided verification and the remaining gap between visual plausibility and factual correctness.
