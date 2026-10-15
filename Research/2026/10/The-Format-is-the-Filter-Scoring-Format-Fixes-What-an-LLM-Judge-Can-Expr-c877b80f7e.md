---
title: "The Format is the Filter: Scoring Format Fixes What an LLM Judge Can Express"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17158"
tags: ["LLM评审", "评分格式", "数据筛选"]
---

# The Format is the Filter: Scoring Format Fixes What an LLM Judge Can Express

固定候选池与解码比较五种评审打分格式，发现0-100分实际仅约7-12个有效档位，二元判定在77-78%提示上最高分并列。

[阅读原文](https://arxiv.org/abs/2610.17158)

## 内容

arXiv:2610.17158v1 Announce Type: new
Abstract: When an LLM judge filters instruction-tuning data, its scoring format (binary verdict, 1--5 rating, 0--100 score, or comparison) is rarely justified or ablated. Holding the candidate pool, judge prompt, decoding and selection budget fixed, we score 15,406 UltraFeedback candidates under five formats with three judges, curate, fine-tune 66 models, and evaluate them with four judges. A 0--100 scale is worth only 7--12 equally used levels, two to three times a 1--5 scale rather than twenty, and a binary verdict leaves the top score tied in 77--78\% of prompts, so most selections are made at random. These properties are set by the format almost independently of the judge. Kendall's $\tau\_b$ hides them: it ranks binary best while $\tau\_a$ and top-1 agreement rank it last, because it discounts the ties a selector must break at random. Both comparative formats inherit a slot bias whose sign differs across judges. Downstream, curated data beat random selection under every evaluation judge, robust to length and markdown adjustment, but no ordering among formats is detectable. We propose four quantities that judge-based curation pipelines should report.
