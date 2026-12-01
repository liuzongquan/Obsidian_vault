---
title: "6px Is Worth a Chinese Character: Context Learning for Visually Ambiguous Symbolic Systems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38978"
tags: ["TinyHanzi", "中文OCR", "超低分辨率"]
---

# 6px Is Worth a Chinese Character: Context Learning for Visually Ambiguous Symbolic Systems

构建5至7像素中文OCR基准TinyHanzi，提出Phrolova-t结合码本与上下文，6px字符识别率达84.2%。

[阅读原文](https://arxiv.org/abs/2611.38978)

## 内容

arXiv:2611.38978v1 Announce Type: new
Abstract: Prior work on extremely low-resolution text targets English and other small alphabets, which does not extend to Chinese, whose thousands of characters each pack many strokes into a square cell. We study OCR on Chinese text only 5--7 pixels tall and build TinyHanzi, a benchmark of eight sub-benches from six games where every video keeps native-resolution frames next to the shrunk targets. On it, the best vision-language model reads 47% of the characters at 5px, and super-resolution makes every reader worse. We attribute this to treating the task as open-ended vision: a 6x6 RGB patch has 2^864 values, but the answer is one of about 3,500 characters. We introduce Phrolova-t, which classifies characters into this codebook and decodes with two layers of context: within a sentence, it multiplies the classifier's and a language model's distributions over the candidate lattice; within a video, high-resolution glyphs teach the low-resolution reader. Phrolova-t reads 84.2% of the characters, 11.3 points above a Qwen3.5-9B LoRA trained on our data (23 at 5px), and is on par with strong VLMs on established benchmarks it never trained on. The benchmark will be released upon copyright authorization; code is at https://github.com/liuyifan22/phrolova\_t.
