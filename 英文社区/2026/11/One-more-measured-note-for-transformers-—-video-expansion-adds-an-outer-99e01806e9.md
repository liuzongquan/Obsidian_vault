---
title: "One more measured note for transformers — video expansion adds an outer marker pair"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-24T23:05:55+08:00"
link: "https://discuss.huggingface.co/t/one-more-measured-note-for-transformers-video-expansion-adds-an-outer-marker-pair/192478"
tags: ["transformers", "Qwen3VLProcessor", "视频标记"]
---

# One more measured note for transformers — video expansion adds an outer marker pair

反馈：transformers 5.23.0中Qwen3VLProcessor视频展开多出一对vision标记。

[阅读原文](https://discuss.huggingface.co/t/one-more-measured-note-for-transformers-video-expansion-adds-an-outer-marker-pair/192478)

## 内容

Hello everyone,

One more measured note for transformers, confirmed on the  
shipped 5.23.0 release with the reporter’s own shape. The  
row carries a small check anyone can run. Sharing it with  
thanks to the reporter of the issue.

**Video expansion adds an outer marker pair (#51132)**

Since 5.10, expanding a video in Qwen3VLProcessor adds one  
vision marker pair too many. The processor’s replacement  
text already carries one pair per frame, and the shared  
expansion replaces only the video token in the templated  
string, so the template’s own outer pair is never consumed.  
Running the shipped method directly on a two-frame video  
gives three start markers and three end markers, where one  
pair per frame — two of each — belongs. Every video prompt  
built this way carries a marker structure no template  
author wrote, and generation proceeds on it quietly.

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

[Read full topic](https://discuss.huggingface.co/t/one-more-measured-note-for-transformers-video-expansion-adds-an-outer-marker-pair/192478)
