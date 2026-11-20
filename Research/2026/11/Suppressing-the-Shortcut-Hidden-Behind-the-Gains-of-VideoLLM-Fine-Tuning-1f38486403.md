---
title: "Suppressing the Shortcut Hidden Behind the Gains of VideoLLM Fine-Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25776"
tags: ["VETO", "VideoLLM微调", "捷径抑制"]
---

# Suppressing the Shortcut Hidden Behind the Gains of VideoLLM Fine-Tuning

提出VETO在微调更新处正交投影抑制文本捷径，七个VideoLLM在分布偏移下优于SFT。

[阅读原文](https://arxiv.org/abs/2611.25776)

## 内容

arXiv:2611.25776v1 Announce Type: new
Abstract: Supervised fine-tuning (SFT) is the stage in which Video Large Language Models (VideoLLMs) advance their capability to reason over video. However, the VideoLLM also learns to answer from textual regularities of its training data, a shortcut that bypasses the video. The regularities behind the shortcut are hard to define at the data level, and the shortcut forms regardless of training epoch, data size, or backbone. The shortcut is hidden behind a rise in accuracy within the training distribution, yet it is not required for the rise and even costs SFT the gain the video offers under distribution shift. We therefore propose Video-Evidence Training via Orthogonal projection (VETO), which intervenes on the fine-tuning update where the shortcut is written rather than on the data. VETO calibrates the subspace that the text alone occupies in the activations of the base model and projects the update onto its orthogonal complement. The VideoLLM is thus left to ground its answer in the full input, with the shortcut suppressed as it forms and never defined. Across seven VideoLLMs, VETO preserves the gain of SFT on the training distribution and suppresses the shortcut. On six benchmarks under shift it gains more than SFT and answers from the full input rather than the shortcut. Code is available at https://github.com/Youngwoo-git/VETO.
