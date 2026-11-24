---
title: "Who Plays What: Same-Instrument Music Separation from Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29411"
tags: ["视频音源分离", "同乐器", "关键点速度"]
---

# Who Plays What: Same-Instrument Music Separation from Video

提出按点击乐手分离同乐器音源的方法，结合视频特征与关键点速度，URMP上58名乐手SDR中位数5.3dB。

[阅读原文](https://arxiv.org/abs/2611.29411)

## 内容

arXiv:2611.29411v1 Announce Type: cross
Abstract: When two musicians in an ensemble play the same instrument, they sound alike and their instruments look alike. Audio-only separators, and audio-visual separators that rely on appearance, cannot tell them apart. What still differs is how each player moves, and when. We study same-instrument per-player separation: a user clicks one musician in a video and receives that musician's sound alone, even when other players in the video play the same instrument. Our model follows the clicked player and describes them with high level video features and the velocities of body and hand keypoints. A pretrained music separator attends to these tokens through cross-attention. Earlier motion-based separators were scored only on synthetic mixtures of solo videos. We give the first per-player evaluation of same-instrument separation on real ensemble recordings. On 58 players in URMP, each sharing an instrument with at least one other player in the piece, our model reaches a median SDR of 5.3 dB, while four released separators, audio-only and audio-visual, stay at or below 0.3 dB. The gap is wider on same-instrument duets, and our model also beats the audio-visual baselines on their own MUSIC benchmark. Tests show that the gain comes from movement: replacing the video with a still frame removes it, and so does shifting the video by a fraction of a second against the audio.
