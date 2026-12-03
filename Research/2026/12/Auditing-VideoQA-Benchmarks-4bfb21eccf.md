---
title: "Auditing VideoQA Benchmarks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02628"
tags: ["VideoQA", "基准审计", "VidCheck"]
---

# Auditing VideoQA Benchmarks

按Grice准则审计主流VideoQA基准，20%以上样本不合格，清洗后模型排名可能变化。

[阅读原文](https://arxiv.org/abs/2612.02628)

## 内容

arXiv:2612.02628v1 Announce Type: cross
Abstract: Video question answering (VideoQA) benchmarks are widely used to compare large vision-language models (VLMs). Model rankings receive close attention, but the quality of the benchmark itself receives less scrutiny. Ideally, benchmarks should consist of visual question-answer samples that have clear, correct answers and address the task of video understanding. When these conditions fail, benchmark scores may misrepresent model capabilities. We turn to Grice's four maxims of cooperative communication to devise guidelines for assessing the validity of video-question-options-answer tuples. These guidelines examine answer correctness and the evidence required to answer, identifying incorrect answer labels (Quality), multiple correct answers (Manner), no correct answer (Relation), and answers that can be obtained without video understanding (Quantity). Using our annotation platform, six annotators audit samples from widely-used VideoQA benchmarks. Each sample receives two independent annotations, followed by reviewer adjudication and a final review. We find that 20% to over 50% of benchmark samples fail at least one check. We re-evaluate leading VLMs on the clean subsets and find that the leaderboard rankings can change. We further post-train a VLM (VidCheck) on our audited annotations, raising automatic detection of problematic samples from chance to 0.77-0.91 AUROC across checks. We release our annotations, clean evaluation subsets, audit protocol, trained model, and open-source annotation platform to enable future VideoQA benchmark audits.
