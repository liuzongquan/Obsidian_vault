---
title: "SCAPE: Condition-Checked Story Graphs for Interactive Video World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40523"
tags: ["SCAPE", "剧情图", "交互视频世界模型"]
---

# SCAPE: Condition-Checked Story Graphs for Interactive Video World Models

用故事图与视觉条件检查控制交互视频世界模型的场景转换，落地转场完成率达79%。

[阅读原文](https://arxiv.org/abs/2611.40523)

## 内容

arXiv:2611.40523v1 Announce Type: cross
Abstract: Interactive video world models generate explorable scenes under real-time camera and text control. Following an authored story in these worlds requires control over which scene comes next and when the transition occurs. We present SCAPE, which guides an interactive video world through an authored story using a story graph and visual condition checks. From a short story text, SCAPE generates the graph, staged cue prompts, and scene key images. Its controller allows only the current scene's outgoing edges, stages cues to bring a transition landmark into view, and changes scene only after a separate decision model checks that the player has reached the landmark in the generated frames. At a branch, the model first identifies which landmark the player is approaching. Three independent models judge blinded frames across 47 generated worlds. On 32 linear worlds, SCAPE completes grounded transitions on 79% of 130 planned transitions, vs. 62% for a timer and 48% for a vision-language director alone, while leaving 17 planned transitions incomplete. Relative to the timer, premature transition share is lower by 31 percentage points (p = 2\*10^-5). On 15 branching worlds, SCAPE takes the player's branch at its landmark in 21 of 30 sessions, vs. 5 for the director alone.
