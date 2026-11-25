---
title: "Optimising VLM Harnesses to Localise Errors in Generated Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30673"
tags: ["Harness Search", "视频错误定位", "VLM"]
---

# Optimising VLM Harnesses to Localise Errors in Generated Videos

论文提出 HSM 自动搜索并合并 VLM 评测流程，用于定位生成视频中的细微错误。

[阅读原文](https://arxiv.org/abs/2611.30673)

## 内容

arXiv:2611.30673v2 Announce Type: replace
Abstract: Identifying subtle errors in generated videos is an important step toward automated video generation, where errors must be detected to assess and refine generated clips. Recent work shows that pretrained vision-language models (VLMs) can localise such errors, but their effectiveness depends strongly on the workflow used: choices about which frames to inspect, which tools and model calls to make, and how to combine predictions can lead to substantially different results. We study VLM harnesses for video error localisation. Instead of relying on manually designed harnesses, we propose Harness Search and Merge (HSM), an algorithm that automatically constructs them by searching over executable evaluation programs. An LLM orchestrator refines candidate harnesses independently on random training subsets, records findings in a memory, and constructively merges complementary candidates. We evaluate HSM on Spotlight, a recently proposed benchmark for localising errors in generated videos. HSM achieves 0.234 $\pm$ 0.012 F1, exceeding the strongest benchmark strategy (0.173 $\pm$ 0.016), and retains its lead on an unseen video generator (0.213 $\pm$ 0.008 versus 0.140 $\pm$ 0.003). On IPV-Bench, it achieves strong localisation performance with lower false-alarm rates than existing optimisation baselines. Together, these results show that searching over complete VLM harnesses can outperform existing evaluation strategies, transfer to an unseen video generator, and reduce false alarms on real videos.
