---
title: "Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02846"
tags: ["VLM评判", "机器人竞技场", "RoboArena"]
---

# Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes

用低成本视频语言模型复判RoboArena全部3879场对局，与人类一致率77.5%，但排名仍有系统性偏差。

[阅读原文](https://arxiv.org/abs/2612.02846)

## 内容

arXiv:2612.02846v1 Announce Type: cross
Abstract: Crowd-sourced real-robot arenas rank generalist policies from human A/B votes, but each vote costs a robot session and a person's attention. We ask whether off-the-shelf video-language models (VLMs) can cast those votes, a hard test of fine-grained, multi-view robot video understanding. We judge all 3,879 public RoboArena sessions with a cheap VLM and compare four judges on random subsets. How the judge is asked matters most: scoring each attempt's progress in both viewing orders agrees with the evaluator on 77.5% of decisive votes at $0.00014 per session, 12.5 points above asking which attempt was better. A stronger judge reaches 86.8%, and the cheap one comes within 1.4 points of it with four times the frames. People re-voting 250 sessions blind agree with the evaluator on 93% of the sessions where they pick a side, against 85% for the cheap judge and 90% for the best one. A judge-only leaderboard reverses 6 of 36 pairs (Kendall's tau = 0.67), more than noise explains. Most reversals involve one policy, towards which the judge leans even within matched sessions; this lean is borderline once corrected for selection, and which closely ranked pairs it flips is not stable. Sending people the judge's least confident sessions halves the error of the policy scores when only 10% of sessions get a human vote, but no hybrid reliably improves the ranking. Two short results explain why: noise keeps each pair's direction in expectation but a per-policy bias does not, and the judge-human correlation caps prediction-powered hybrids at about 1.5 times their human votes. Cheap judges can triage a robot arena; they cannot yet replace it.
