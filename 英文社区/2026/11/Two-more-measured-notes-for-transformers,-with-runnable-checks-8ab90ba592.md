---
title: "Two more measured notes for transformers, with runnable checks"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-24T23:02:00+08:00"
link: "https://discuss.huggingface.co/t/two-more-measured-notes-for-transformers-with-runnable-checks/192477"
tags: ["transformers", "并发start", "异步排序"]
---

# Two more measured notes for transformers, with runnable checks

反馈：transformers 5.23.0并发start会生成管理器未跟踪的循环，异步路径缺少reset写入排序。

[阅读原文](https://discuss.huggingface.co/t/two-more-measured-notes-for-transformers-with-runnable-checks/192477)

## 内容

Hello everyone,

Two more measured notes for transformers, both on the  
continuous batching serving path and both filed this  
morning by other reporters. Each row carries a small check  
anyone can run. Sharing them with thanks to the reporters  
of both issues.

**Concurrent start() spawns loops the manager never tracks (#51104)**

On shipped transformers 5.23.0, the reporter’s script,  
unchanged, multi-starts in 8 of 10 trials: the live loops  
per trial run 4, 6, 3, 5, 2, 3, 3, and 6, while the manager  
tracks exactly one throughout. The check and the assignment  
of the generation thread are separate steps, so two callers  
can both pass the check in the same instant. One lock held  
across the check and the assignment, covering the start,  
stop, and join writes to that field, is the shape that  
closes it.

**The async path carries no ordering tie for its reset writes (#51114)**

A read of the file on main shows the shape plainly: the  
init and reset writes run before the compute stream exists,  
the async wrapper then removes that stream from both pairs,  
and the one event tie in the file orders the transfer  
before compute — nothing orders the reset writes before the  
transfer reads those tensors. This row rests on that code  
read joined with the reporter’s own run; a confirming run  
on a graphics seat is still owed, and the row says so.

The rows, with their checks and full numbers, live on the  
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

[Read full topic](https://discuss.huggingface.co/t/two-more-measured-notes-for-transformers-with-runnable-checks/192477)
