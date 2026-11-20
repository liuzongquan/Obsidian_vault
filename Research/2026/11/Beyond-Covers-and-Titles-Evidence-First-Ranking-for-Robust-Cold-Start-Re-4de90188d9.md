---
title: "Beyond Covers and Titles: Evidence-First Ranking for Robust Cold-Start Recommendation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26249"
tags: ["冷启动推荐", "EFR排序", "REAP攻击"]
---

# Beyond Covers and Titles: Evidence-First Ranking for Robust Cold-Start Recommendation

揭示封面/标题包装可操纵冷启动排序，提出以视频本体为主的证据优先排序EFR。

[阅读原文](https://arxiv.org/abs/2611.26249)

## 内容

arXiv:2611.26249v1 Announce Type: new
Abstract: Short-video platforms rank new uploads before anyone has watched them, using content towers that read a video's cover, title and frames. Existing attacks on content-aware recommenders perturb pixels or features and ignore platform re-encoding, and existing defenses train against norm-bounded perturbations that neither match real edits nor preserve recommendation quality. We show with REAP, a realizable attack through {a simulated platform channel (H.264 transcoding, rescaling, cropping and JPEG)}, that packaging edits raise a cold video by 32.0 rank-percentile points in unrelated audiences. We then observe that cold-start ranking does not need the packaging at all: a tower that sees only the video body ranks cold items best. Building on this, we propose Evidence-First Ranking (EFR), which scores cold videos from their body, admits packaging only through a support-gated residual bounded by $\gamma$, and merges cold and warm rankings by rank percentile, yielding an exact certificate against any packaging edit. On MicroLens-100K, EFR cuts the attack gain by 81% and raises cold-start Recall@100 from 0.1133 to 0.170, while keeping the merged NDCG@10 within 4% of the undefended system.
