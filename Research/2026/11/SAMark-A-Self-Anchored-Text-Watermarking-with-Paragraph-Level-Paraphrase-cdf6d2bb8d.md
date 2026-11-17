---
title: "SAMark: A Self-Anchored Text Watermarking with Paragraph-Level Paraphrase Robustness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25796"
tags: ["SAMark", "文本水印", "段落改写鲁棒"]
---

# SAMark: A Self-Anchored Text Watermarking with Paragraph-Level Paraphrase Robustness

提出自锚定语义水印SAMark，段落级改写攻击下TP@FP1%最高达90.2%，优于最强基线30%以上。

[阅读原文](https://arxiv.org/abs/2605.25796)

## 内容

arXiv:2605.25796v4 Announce Type: replace-cross
Abstract: Semantic-level watermarking (SWM) improves robustness against text modifications by treating sentences as the basic unit. However, robustness to paragraph-level paraphrasing remains difficult because such attacks globally disrupt watermark signals by changing sentence order. In this work, we propose SAMark, a self-anchored watermarking framework that removes the dependency on sentence order by establishing a step-independent green region in semantic space. To improve detectability, we introduce a multi-channel hyperbolic scoring mechanism that amplifies watermark signals while suppressing noise from weakly aligned candidates. We further propose a diversity-aware filtering strategy that combines hard filtering with soft regularization, extending beyond simple n-gram repetition filters to address semantic redundancy. Experimental results show that SAMark achieves up to 90.2% TP@FP1% under typical paragraph-level paraphrasing attacks, outperforming the strongest prior baseline by more than 30% on average, while maintaining generation quality competitive with unwatermarked text and breaking the robustness-quality trade-off that limits prior methods. Our code will be released at [this URL](https://github.com/Z1zs/SAMark).
