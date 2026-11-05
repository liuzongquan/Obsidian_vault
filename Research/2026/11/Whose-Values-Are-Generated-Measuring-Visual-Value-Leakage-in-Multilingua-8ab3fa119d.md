---
title: "Whose Values Are Generated? Measuring Visual Value Leakage in Multilingual Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05578"
tags: ["VisionValueBench", "文化价值", "文生图"]
---

# Whose Values Are Generated? Measuring Visual Value Leakage in Multilingual Text-to-Image Generation

提出VisionValueBench，评测多语言文生图中的文化价值泄漏，发现图像偏向特定价值取向。

[阅读原文](https://arxiv.org/abs/2611.05578)

## 内容

arXiv:2611.05578v1 Announce Type: new
Abstract: Text-to-image (T2I) systems serve users across languages and cultural contexts. However, evaluations of cultural representation focus mainly on recognizable elements such as landmarks, clothing, and activities, overlooking the cultural values that generated images convey. To bridge this gap, we introduce VisionValueBench, a multilingual benchmark that operationalizes six of Hofstede's cultural value dimensions (e.g., individualism versus collectivism) to investigate how T2I systems frame neutral social situations through a particular cultural orientation. We find that value-neutral prompts, which admit diverse cultural interpretations, nonetheless yield images that favor particular value orientations, a phenomenon we call visual value leakage. We evaluate prompts varying in language and geographic cues across 960 social scenarios and six T2I configurations. Generated images consistently favor the same value orientations across all six dimensions, for example, equality over hierarchy (low power distance), individual autonomy over group obligation (individualism), and enjoyment over restraint (indulgence). Prompt language has limited influence on these orientations, whereas geographic cues shift some dimensions toward the associated cultural values while largely preserving the prevailing orientations. These findings reveal substantial homogeneity in the cultural values conveyed by T2I systems worldwide.
