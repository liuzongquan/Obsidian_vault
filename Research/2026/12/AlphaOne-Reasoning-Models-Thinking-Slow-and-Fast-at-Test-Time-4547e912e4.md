---
title: "AlphaOne: Reasoning Models Thinking Slow and Fast at Test Time"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.24863"
tags: ["推理模型", "测试时扩展", "AlphaOne"]
---

# AlphaOne: Reasoning Models Thinking Slow and Fast at Test Time

提出AlphaOne在测试时统一调度慢思考与快思考，支持密集慢到快推理调制。

[阅读原文](https://arxiv.org/abs/2505.24863)

## 内容

arXiv:2505.24863v2 Announce Type: replace
Abstract: This paper presents AlphaOne ($\alpha$1), a universal framework for modulating reasoning progress in large reasoning models (LRMs) at test time. $\alpha$1 first introduces $\alpha$ moment, which represents the scaled thinking phase with a universal parameter $\alpha$. Within this scaled pre-$\alpha$ moment phase, it dynamically schedules slow thinking transitions by modeling the insertion of reasoning transition tokens as a Bernoulli stochastic process. After the $\alpha$ moment, $\alpha$1 deterministically terminates slow thinking with the end-of-thinking token, thereby fostering fast reasoning and efficient answer generation. This approach unifies and generalizes existing monotonic scaling methods by enabling flexible and dense slow-to-fast reasoning modulation. Extensive empirical studies on various challenging benchmarks across mathematical, coding, and scientific domains demonstrate $\alpha$1's superior reasoning capability and efficiency. Project page: https://alphaone-project.github.io/
