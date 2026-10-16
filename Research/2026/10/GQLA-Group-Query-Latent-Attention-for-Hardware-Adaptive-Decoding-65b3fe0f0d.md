---
title: "GQLA: Group-Query Latent Attention for Hardware-Adaptive Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.15250"
tags: ["GQLA", "KV缓存", "DeepSeek-V3.1"]
---

# GQLA: Group-Query Latent Attention for Hardware-Adaptive Decoding

提出组查询潜在注意力GQLA，支持MQA吸收与GQA双路径，转换后的DeepSeek-V3.1在H20上吞吐提升22%-35%。

[阅读原文](https://arxiv.org/abs/2605.15250)

## 内容

arXiv:2605.15250v4 Announce Type: replace-cross
Abstract: Decoding efficiency depends on KV-cache traffic, computation, and parallelism. Multi-head Latent Attention (MLA) offers absorbed and head-expanded forms, but its head-specific projections limit grouped KV sharing. We introduce Group-Query Latent Attention (GQLA), whose group-shared up-projections preserve a joint latent and enable a shardable expanded cache. The same weights support equivalent MQA-absorb and GQA execution using existing kernels. Roofline analysis relates path preference to GPU compute-to-bandwidth ratio and tensor parallelism (TP): absorption trades traffic for computation and replicates the latent across ranks; GQA shards KV groups. Pretraining with eight query heads per group yields terminal training losses close to MLA's across the tested model scales at matched tokens. TransGQLA converts GQA and MLA checkpoints using calibration data. Without gradient updates, converted DeepSeek-V3.1-Base achieves 77.79% eight-task accuracy versus the source's 77.84%, while WikiText-2 perplexity rises from 3.21 to 6.05. On eight H20-3e GPUs, its GQA path improves output throughput over MQA-absorb by 22.42--34.97% at matched resident batches across 8K--64K inputs. Its smaller per-rank cache permits larger batches, giving 50.07% in a separate capacity-tuned comparison. These results support multiple execution paths as an architectural means of adapting decoding to hardware and parallelism.
