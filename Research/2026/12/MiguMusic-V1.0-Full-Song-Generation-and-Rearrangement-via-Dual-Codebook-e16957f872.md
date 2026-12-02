---
title: "MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01638"
tags: ["MiguMusic", "双码本", "全曲生成"]
---

# MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement

提出双目标音乐分词器与级联扩散细化，支持歌词到整曲生成与重编曲，在音乐生成榜接近Mureka V9.5。

[阅读原文](https://arxiv.org/abs/2612.01638)

## 内容

arXiv:2612.01638v1 Announce Type: cross
Abstract: Full-song generation from lyrics and style descriptions requires audio tokens that are predictable over long sequences yet retain enough acoustic detail for high-fidelity stereo synthesis. To meet both requirements, we introduce the Dual-Objective Music Tokenizer (DoMT), a dual-codebook codec jointly trained for next-token prediction and flow-matching reconstruction. DoMT represents musical content in a semantic stream and complementary acoustic detail in an aligned residual stream. Building on this alignment, a shared causal language model predicts both streams in parallel. We render the generated streams with two cascaded diffusion transformers. The first performs cross-domain reconstruction, using both discrete token streams to condition a flow from noise to a continuous stereo audio latent. The second performs in-domain refinement, starting from the noise-perturbed reconstruction and applying a learned flow within the same latent space to improve timbre, transients, and spatial detail. Feedback on rendered songs supports both preference optimization and iterative rearrangement. We combine scores from SongBench, CMI-RM, and AudioBox into a composite reward and use the resulting candidate rankings for offline direct preference optimization. For rearrangement, a music creation harness plans and renders candidate arrangements, then evaluates prompt adherence and musical quality separately. The harness uses this feedback to identify passages for revision, applies a masked chain of thought in ABC notation to guide the edits, and renders the revised arrangement for another round of evaluation. User selections, ratings, and edits inform subsequent updates to the workflow. On the Artificial Analysis music generation leaderboard, our model ranks close to Mureka V9.5.
