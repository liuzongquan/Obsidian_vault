---
title: "The Old Scene Lives in the Cache: Diagnosing and Shedding Stale History in Streaming Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32116"
tags: ["Molt Forcing", "流式视频生成", "场景切换"]
---

# The Old Scene Lives in the Cache: Diagnosing and Shedding Stale History in Streaming Video Generation

诊断流式视频生成缓存旧场景问题，提出免训练Molt Forcing在切场景时保留主体去除旧物。

[阅读原文](https://arxiv.org/abs/2611.32116)

## 内容

arXiv:2611.32116v1 Announce Type: new
Abstract: Switching scenes while preserving the original subject in streaming video generation exposes a conflict: cached history helps maintain the subject but also sustains old-scene objects that should disappear. Through controlled interventions on text conditioning, denoising steps, the local window, and the attention sink, we identify how cached visual history keeps this obsolete content. When the original frames remain in the cache, KV flush and sink recomputation still leave old-scene objects in the generated videos. Replacing this history with target-scene history largely removes those objects, but also changes the subject, reducing face similarity to the pre-switch subject. We then propose Molt Forcing, a training-free method that rebuilds scene history from a cold-start target scene while selectively retaining subject tokens from the original cache. Across 16 scene families, Molt Forcing removes old-scene objects at least as reliably as an Echo-Forcing hard cut while keeping the subject much closer to its pre-switch appearance.
