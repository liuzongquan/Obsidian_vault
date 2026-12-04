---
title: "Remembering Faces for Long-Range Human Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04681"
tags: ["PHALP++", "人脸记忆", "长视频跟踪"]
---

# Remembering Faces for Long-Range Human Tracking

PHALP++在3D人体跟踪中加入人脸身份线索与持久记忆，电视剧场景strict IDF1达77.8远超端到端跟踪器。

[阅读原文](https://arxiv.org/abs/2612.04681)

## 内容

arXiv:2612.04681v1 Announce Type: new
Abstract: Multi-person tracking in long, edited video is a problem of identity rather than motion. Modern trackers propagate identities through spatiotemporal continuity, and do so well; but every shot boundary and every long absence severs that thread, and the tracker must then answer not where a person will be, but who they are. We present PHALP++, an extension of the PHALP 3D human tracker with three additions: a face identity cue in the association cost; a persistent per-identity memory of the clearest faces and the most recent body appearances; and a memory decision stage, invoked at shot boundaries and re-identifications, in which a learned reader weighs the whole memory of every candidate while a transparent rule bounds which links it may make. On a TV series and two feature films, PHALP++ keeps identities far more consistently than recent end-to-end trackers (strict IDF1 77.8 vs. 30.9 on The Big Bang Theory, 78.2 vs. 59.1 on Hannah and Her Sisters, 36.1 vs. 12.1 on Titanic), exceeds a SAM 3 oracle prompted with ground-truth identities on two of the three, and remains the best non-oracle method on PoseTrack21.
