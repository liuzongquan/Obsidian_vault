---
title: "Endogenous and Exogenous Memory for World Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35690"
tags: ["EM-WAM", "世界动作模型", "长程操作"]
---

# Endogenous and Exogenous Memory for World Action Models

提出内源与外源双记忆的世界动作模型EM-WAM，在RMBench达81.7%，实机60次试验成功57次。

[阅读原文](https://arxiv.org/abs/2611.35690)

## 内容

arXiv:2611.35690v1 Announce Type: cross
Abstract: World action models (WAMs) are effective at short-horizon manipulation skills, but extending them to long-horizon tasks requires remembering earlier information that is no longer visible. Existing methods typically either retain all past frames, or compress frames by their position in the episode rather than by their content, or select what to keep by content but rely on additional supervision. Moreover, even when the relevant frame is kept, an unexpected event, which cannot be predicted from the observed history, is often visible in a small region for only a few frames, so the policy may not attend to it. To address both limitations, we present EM-WAM, a world action model with two complementary memories, which use the video expert's own signals without additional supervision. Specifically, the endogenous memory is driven top-down by the task goal and records how the state changes as the task progresses. It uses a state-refresh score from the gated layers of the video expert to retain informative frames in full and compress the others into a few visual summary tokens. The exogenous memory is driven bottom-up by unexpected events. It stores these events and uses them to modulate the action expert, even after they are no longer visible. To evaluate how a policy maintains and updates its memory, we introduce RMBench-Dynamic, a benchmark of eight dual-arm manipulation tasks with unexpected events. Experiments show that EM-WAM achieves state-of-the-art performance on both RMBench (81.7%) and RMBench-Dynamic (58.8%), and succeeds in 57 of 60 real-robot trials.
