---
title: "How Many Exposures Does a World Model Need? Learning Mechanics in Unseen Games at Test Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12324"
tags: ["WARC", "ARC-AGI-3", "世界模型"]
---

# How Many Exposures Does a World Model Need? Learning Mechanics in Unseen Games at Test Time

提出MechEval度量世界模型掌握单个机制所需曝光次数，配合测试时自适应的WARC在100次曝光内让机制数达70%准确率翻倍。

[阅读原文](https://arxiv.org/abs/2611.12324)

## 内容

arXiv:2611.12324v2 Announce Type: replace-cross
Abstract: Learning the rules, or mechanics, of unseen environments from limited interaction is a central challenge for neural world models. Yet task success also depends on goal discovery and exploration, while aggregate prediction accuracy can hide failures on infrequently encountered mechanics. We introduce MechEval to measure how much experience a world model needs to predict each mechanic's effects. Using annotations from game programs, MechEval tracks 69 recurring mechanics across 20 public ARC-AGI-3 games and measures accuracy on the cells each mechanic changes as a function of its prior occurrences, or exposures. Experiments with WARC (World model for ARC-AGI-3), a vision transformer pretrained on other games, show that test-time adaptation substantially improves prediction in unseen games. On learning curves averaged across recordings, WARC brings more than twice as many mechanics as any baseline to a criterion of 70% accuracy, averaged over the exposures so far, within 100 exposures. The adapted model also improves action efficiency: WARC-Agent, which pairs WARC with a fixed graph explorer, triples the explorer's official efficiency score on public ARC-AGI-3 games, with most of the gain coming from test-time training. Code is available at https://github.com/third-intelligence/WARC.
