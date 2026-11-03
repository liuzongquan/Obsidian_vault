---
title: "What Helps Denoising Can Hurt Memory: Rethinking History in Long Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00937"
tags: ["Commit Forcing", "长视频生成", "历史记忆"]
---

# What Helps Denoising Can Hurt Memory: Rethinking History in Long Video Generation

论文发现历史上下文在提交阶段可能损害长视频一致性，提出免训练Commit Forcing链式提交规则，6个生成器VBench质量均提升。

[阅读原文](https://arxiv.org/abs/2611.00937)

## 内容

arXiv:2611.00937v1 Announce Type: new
Abstract: Autoregressive video generators produce long videos block by block, using historical context to maintain temporal consistency. After denoising, a committing pass encodes each clean block into keys and values (KV) that later blocks read, and the same clean block can be encoded into different KV depending on the history it reads. We therefore study historical context not only as a condition for denoising but also as an input to committing. Older historical context that supports denoising can harm subsequent generation when read during committing. At fixed context size and temporal positions, older historical context lowers mean clip-to-clip Subject Consistency. Across 5 generator configurations supporting longer contexts, consistency rises, plateaus, and then declines as committing context expands. Motivated by these findings, we propose Commit Forcing, a training-free rule that organizes committing into a chain. During committing, each block reads only the preceding block's stored KV, so older historical context reaches new entries only through the chain. We apply this rule to 6 pretrained generators. On 60-second VBench, Commit Forcing improves Quality and Total on all 6 generators, by up to 1.27 Quality points and 1.10 Total points. Long-range consistency gains extend to 240-second videos. In a blinded comparison on 120-second LongLive videos, Commit Forcing achieves win rates of 83.5% for subject and scene consistency and 82.9% for overall preference against the base generator, excluding ties.
