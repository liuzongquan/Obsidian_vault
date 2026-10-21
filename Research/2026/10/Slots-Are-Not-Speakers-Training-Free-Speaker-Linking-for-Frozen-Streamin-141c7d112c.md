---
title: "Slots Are Not Speakers: Training-Free Speaker Linking for Frozen Streaming Diarizers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28053"
tags: ["说话人链接", "流式分离", "DER"]
---

# Slots Are Not Speakers: Training-Free Speaker Linking for Frozen Streaming Diarizers

提出免训练因果链接器，让冻结的流式说话人日志模型跟踪超过槽位数量的说话人，1418场会话上超槽位DER从36.8%降至22.6%，法庭cpWER从82.7%降至24.4%。

[阅读原文](https://arxiv.org/abs/2610.28053)

## 内容

arXiv:2610.28053v1 Announce Type: cross
Abstract: This paper presents a causal, training-free linker that allows a frozen streaming diarizer to track more speakers than it has output slots. Streaming end-to-end diarizers such as Streaming Sortformer emit a fixed number N of concurrent speaker slots. Above N speakers, they keep detecting speech but reuse slots across people, because N bounds how many speakers the model can express at once, not how many it will meet. The linker uses only the host's slot posteriors and the audio. It keeps the frames where one slot is active, splits each slot where the speaker changes, embeds each piece with an off-the-shelf speaker encoder, and matches it against a bank of speakers seen so far. It only relabels, so missed speech and false alarm are identical to the host's and every gain is a reduction in speaker confusion. On 1418 sessions from eight corpora, it reduces the 4-slot host's DER above its cap from 36.8% to 22.6%, and barely moves it below the cap. The same constants transfer to the host's 8-slot successor and to two streaming EEND hosts from a different model family. On courtroom hearings with up to 23 speakers it reduces cpWER from 82.7% to 24.4%.
