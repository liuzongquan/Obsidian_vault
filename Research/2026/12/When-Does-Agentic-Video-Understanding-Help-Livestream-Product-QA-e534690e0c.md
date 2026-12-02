---
title: "When Does Agentic Video Understanding Help Livestream Product QA?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01363"
tags: ["直播商品问答", "视频智能体", "基准"]
---

# When Does Agentic Video Understanding Help Livestream Product QA?

构建直播商品问答基准，含167场直播的401个开放问题，比较一次性片段选择与智能体搜索，发现需看可见细节时智能体增益最大。

[阅读原文](https://arxiv.org/abs/2612.01363)

## 内容

arXiv:2612.01363v1 Announce Type: new
Abstract: Product question answering in long-form shopping livestreams requires linking a host's statements to the items they describe. An automatic speech recognition (ASR) transcript may capture the requested fact while leaving the product ambiguous. Comparing a video agent with transcript retrieval alone leaves open how much the agent gains from seeing the products and how much it gains from deciding where to look next. We introduce Livestream Product QA, a benchmark of 401 open-ended questions from 167 shopping livestreams, with each fact in a reference answer linked to its product and supporting video intervals. We add frames to a fixed set of retrieved transcript passages, then compare one-shot clip selection with agentic search under the same 32-frame cap. We also evaluate the visual policies on LVBench and LongVideoBench. When the transcript leaves the product ambiguous, frames improve product identification more than answer accuracy. Across all three models, agentic search yields its largest gain over one-shot selection when the requested detail must be seen. For Gemini 3.1 Pro Preview, accuracy improves by 4.02 percentage points when the transcript alone suffices and by 15.12 points when the answer depends on a visible detail, at a similar additional cost of about 20,000 estimated tokens per question.
