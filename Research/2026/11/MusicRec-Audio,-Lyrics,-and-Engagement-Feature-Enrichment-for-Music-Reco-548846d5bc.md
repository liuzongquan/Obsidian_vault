---
title: "MusicRec: Audio, Lyrics, and Engagement Feature Enrichment for Music Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.00125"
tags: ["MusicRec", "音乐推荐", "多模态融合"]
---

# MusicRec: Audio, Lyrics, and Engagement Feature Enrichment for Music Recommendation

提出MusicRec多模态音乐推荐框架，融合音频、歌词与LLM生成元数据，Recall最高提升95%。

[阅读原文](https://arxiv.org/abs/2606.00125)

## 内容

arXiv:2606.00125v2 Announce Type: replace-cross
Abstract: Music recommendation systems typically treat songs as opaque tokens, relying on interaction histories that overlook semantic or acoustic content. Prior LLM-augmented, multimodal, and text-enhanced sequential recommenders partially combine semantic, acoustic, or engagement signals, and none jointly model all three within a unified LLM-based framework grounded in song content. In this work, we propose a multimodal framework for session-based music recommendation that enriches the LastFM-1K dataset with three complementary signals: (1) audio and lyric embeddings from pretrained music and text models, (2) LLM-generated semantic metadata using the MGPHot schema, and (3) listening completion ratios. We validate the generated metadata against human MGPHot annotations across all 58 attributes. We extend the E4SRec framework with multimodal features, ItemID encoder backbones including SASRec, BERT4Rec, and GRU4Rec, and LLM backbones including LLaMA-2-13B, Qwen2.5-7B-Instruct, and LLaMA-3-70B across zero-shot and fine-tuned settings. In addition, we evaluate four multimodal fusion strategies, benchmark five audio and five lyric encoders, and compare Spotify audio attributes with LLM-generated MGPHot metadata. Our experiments show that content-based features improve over ID-only baselines by up to 95% in Recall and 79% in NDCG, with the largest gains when the ItemID baseline is weakest. Fine-tuning substantially improves over zero-shot, after which the best audio or lyric setup outperforms the ID-only baseline for every backbone. Naive multimodal fusion does not always yield additive improvements, highlighting challenges in cross-modal integration, while structured LLM-generated metadata proves more useful than Spotify audio attributes. We release a large-scale multimodal benchmark for music recommendation research.
