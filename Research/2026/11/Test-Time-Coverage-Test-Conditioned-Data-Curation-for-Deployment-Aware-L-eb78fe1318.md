---
title: "Test-Time Coverage: Test-Conditioned Data Curation for Deployment-Aware Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.22697"
tags: ["TTCov", "数据筛选", "测试分布"]
---

# Test-Time Coverage: Test-Conditioned Data Curation for Deployment-Aware Learning

提出TTCov，用测试侧信息构建任务图谱并筛选训练数据，提升自动驾驶部署匹配。

[阅读原文](https://arxiv.org/abs/2607.22697)

## 内容

arXiv:2607.22697v2 Announce Type: replace
Abstract: Deployed AI systems are often trained from broad candidate data pools, necessitating data curation towards the deployment test distribution. However, standard data curation methods score training-side criteria rather than directly optimizing deployment match. We introduce TTCov (Test-Time Coverage), a data-level test-conditioned curation method that uses test-side information before training instead of updating model weights at inference. TTCov decomposes deployment-conditioned curation into coverage and distribution. To represent coverage, it builds a task Atlas, a collection of LLM-based atomic propositions (APs) describing deployment-relevant concepts, seeded from open task knowledge and expanded with unmatched APs extracted from unlabeled deployment samples. To represent distribution, it instantiates the matched deployment APs with their frequencies, yielding a Knowledge Atlas (K-Atlas) that operationalizes the deployment distribution as a curation target. TTCov then selects a budgeted training set whose deployment APs distribution approximates this target. We apply TTCov towards autonomous driving (AD), keeping adaptation off the inference path while selecting data with greater deployment-relevant coverage, closer K-Atlas matching, and stronger downstream end-to-end driving performance than data-curation baselines, including seamless adaptability to novel domains via city-to-city expansion. Code available at https://github.com/NVlabs/TTCov.
