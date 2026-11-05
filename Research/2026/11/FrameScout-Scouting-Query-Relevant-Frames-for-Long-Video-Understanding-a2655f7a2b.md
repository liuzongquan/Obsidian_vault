---
title: "FrameScout: Scouting Query-Relevant Frames for Long Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.23975"
tags: ["FrameScout", "长视频理解", "关键帧选择"]
---

# FrameScout: Scouting Query-Relevant Frames for Long Video Understanding

提出流式关键帧选择器FrameScout，用帧-查询对比目标提升长视频问答效果。

[阅读原文](https://arxiv.org/abs/2610.23975)

## 内容

arXiv:2610.23975v2 Announce Type: replace
Abstract: Long video understanding requires VideoLLMs to answer queries about videos spanning tens of minutes to hours, but such long videos produce far more visual tokens than current VideoLLMs can process. To address this issue, keyframe selectors are proposed to select the most query-relevant frames by computing the similarity between frame and query embeddings. Existing selectors either encode frames independently without temporal context or process chunks in isolation with ranking objectives that are difficult to optimize. To alleviate those limitations, we propose FrameScout with two core designs: (i) a streaming selector architecture that leverages a sliding-window KV cache and successor aggregation to produce temporally-contextualized frame embeddings; (ii) a frame-query contrastive objective that aligns frame and query embeddings in a shared space, directly training the selector to distinguish relevant frames from irrelevant ones. Extensive experiments on three long-video benchmarks and six base VideoLLMs demonstrate that FrameScout consistently achieves state-of-the-art performance. Code is available at https://github.com/Hubert-1102/FrameScout.
