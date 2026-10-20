---
title: "When Guidance Becomes a Guard: Early Interception of Unsafe Inputs in Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26452"
tags: ["CSTI", "文生图安全", "早期拦截"]
---

# When Guidance Becomes a Guard: Early Interception of Unsafe Inputs in Text-to-Image Generation

论文提出CSTI利用无分类器引导的条件响应统计做早期风险拦截，在5%FPR下优于六个基线，生成延迟降低超60%。

[阅读原文](https://arxiv.org/abs/2610.26452)

## 内容

arXiv:2610.26452v1 Announce Type: new
Abstract: Text-to-image diffusion models can produce unsafe content, while output filtering intervenes only after synthesis. We investigate whether native generation signals enable early detection of unsafe and adversarial inputs. We find that classifier-free guidance exposes strong safety signals in conditional responses, accessible through compact statistics and linear readouts. Based on this finding, we propose Conditional Semantic Trajectory Interception (CSTI), which aggregates activation contrasts between conditional and unconditional responses at early checkpoints for calibrated risk detection. CSTI fits concept-specific detectors using canonical concept and safe examples, without attack samples, intermediate image decoding, or generator modification. Across five generators, four adversarial attack collections, and two general NSFW datasets, CSTI achieves the strongest overall performance among six baselines at a matched 5% FPR. Early interception reduces generation latency by over 60% on intercepted paths. These results demonstrate the effectiveness of native conditional responses for early safety interception.
