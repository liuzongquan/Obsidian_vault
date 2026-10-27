---
title: "Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32046"
tags: ["TTME", "测试时记忆", "科学发现"]
---

# Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery?

论文提出 Test-Time Memory Evolution 替代测试时训练，五个数学任务上均优于 TTT，同时减少 82.8%-84.6% 的 FLOPs。

[阅读原文](https://arxiv.org/abs/2610.32046)

## 内容

arXiv:2610.32046v1 Announce Type: new
Abstract: Recent \emph{test-time training} (TTT) frameworks have enabled open-weight large language models (LLMs) to outperform inference-only frameworks powered by frontier models on scientific discovery tasks. However, TTT introduces additional computational cost for online weight updates during the discovery process, making computational efficiency an important consideration when scaling to larger models. This motivates us to explore an efficient \emph{test-time adaptation} method for scientific discovery. We introduce \emph{Test-Time Memory Evolution} (TTME), a plug-and-play test-time adaptation method, as an alternative to TTT. TTME continually updates the external memory by distilling the experience to guide subsequent discovery without updating model weights. To have a clean comparison, we evaluate TTME and TTT under the same discovery framework, replacing only the test-time adaptation method. Our evaluation shows that TTME outperforms TTT on all five mathematical tasks, while reducing computational cost by $82.8$-$84.6\%$ in FLOPs and $47.7$-$58.4\%$ in runtime. These results establish TTME as an effective and computationally efficient alternative to TTT in the evaluated discovery settings.
