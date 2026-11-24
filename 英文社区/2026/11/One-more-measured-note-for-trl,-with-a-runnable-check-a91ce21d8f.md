---
title: "One more measured note for trl, with a runnable check"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-24T23:07:28+08:00"
link: "https://discuss.huggingface.co/t/one-more-measured-note-for-trl-with-a-runnable-check/192479"
tags: ["trl", "DPOTrainer", "指标覆盖"]
---

# One more measured note for trl, with a runnable check

反馈：DPOTrainer评估指标前缀固定，多个命名评估集时后者DPO指标覆盖前者。

[阅读原文](https://discuss.huggingface.co/t/one-more-measured-note-for-trl-with-a-runnable-check/192479)

## 内容

Hello everyone,

One more measured note for trl, read firsthand in the  
current main source with the responsible expression run.  
The row carries a small check anyone can run. Sharing it  
with thanks to the reporter of the issue.

**Named eval sets collide on the DPO metric keys (#8307)**

DPOTrainer prefixes its eval metrics with a fixed eval\_  
and no part of the eval set’s name, while evaluation runs  
once per named set with that set’s own prefix. Run as the  
shipped expression, the metric dicts for two different  
named sets produce identical key sets, so in the log  
history the second set’s DPO metrics overwrite the  
first’s, for every set after the first. Single-set logs  
are unaffected; the loss only shows when two or more  
named sets are compared, which is exactly when the  
numbers matter most.

The row, with its check and full numbers, lives on the  
Corrections Desk — 130 rows across eleven libraries, and  
still growing:

[huggingface.co](https://huggingface.co/datasets/nootxlm/corrections-desk)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/4/e/4eb5f8ea7bcbc8eee18be031a6775494f3f0f55a_2_690x372.png)

### [nootxlm/corrections-desk · Datasets at Hugging Face](https://huggingface.co/datasets/nootxlm/corrections-desk)

Dataset. Explore, preview and download it on Hugging Face.

If a measurement disagrees with what you see, the check is  
the fastest way to show it — each one prints its numbers  
either way.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/one-more-measured-note-for-trl-with-a-runnable-check/192479)
