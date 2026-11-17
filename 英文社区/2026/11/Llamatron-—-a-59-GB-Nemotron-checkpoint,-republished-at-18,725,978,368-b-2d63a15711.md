---
title: "Llamatron — a 59 GB Nemotron checkpoint, republished at 18,725,978,368 bytes"
source: "Hugging Face Forums"
category: "英文社区"
score: 80
published: "2026-11-17T07:55:30+08:00"
link: "https://discuss.huggingface.co/t/llamatron-a-59-gb-nemotron-checkpoint-republished-at-18-725-978-368-bytes/191954"
tags: ["Llamatron", "Nemotron-3", "重要性引导舍入"]
---

# Llamatron — a 59 GB Nemotron checkpoint, republished at 18,725,978,368 bytes

作者发布 Llamatron，将 Nemotron-3-Nano-30B 检查点从约59GB压至18.7GB，靠重要性引导舍入保住关键权重质量。

[阅读原文](https://discuss.huggingface.co/t/llamatron-a-59-gb-nemotron-checkpoint-republished-at-18-725-978-368-bytes/191954)

## 内容

Hello — sharing a build we published on the Hub: nootxlm/Llamatron.

It starts from NVIDIA’s Nemotron-3-Nano-30B-A3B checkpoint, about 59 GB in its stock form. The published build is 18,725,978,368 bytes — roughly 3.2 times smaller. The shrink comes from importance-guided rounding: the weights that matter least are rounded hardest, and the ones that carry the model are kept fine.

We checked quality against plainer copies of the same shrink as we went; the guided build held where the plain ones did not. The model page carries the details: [nootxlm/Llamatron · Hugging Face](https://huggingface.co/nootxlm/Llamatron)

Happy to answer questions about the method or the checks.

2 posts - 1 participant

[Read full topic](https://discuss.huggingface.co/t/llamatron-a-59-gb-nemotron-checkpoint-republished-at-18-725-978-368-bytes/191954)
