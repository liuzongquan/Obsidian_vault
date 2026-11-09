---
title: "Separating retrieval failures from generation failures in a RAG app"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-09T12:40:48+08:00"
link: "https://discuss.huggingface.co/t/separating-retrieval-failures-from-generation-failures-in-a-rag-app/191586"
tags: ["RAG", "检索失败", "分块策略"]
---

# Separating retrieval failures from generation failures in a RAG app

团队标注约200条失败对话，发现约七成错误源自检索，改进分块与标题后答案质量提升而无需换模型。

[阅读原文](https://discuss.huggingface.co/t/separating-retrieval-failures-from-generation-failures-in-a-rag-app/191586)

## 内容

A team built a question-answering assistant over internal policy documents. Users kept reporting wrong answers, and the team’s first instinct was to try a bigger model.

Before changing anything, they labeled about 200 failed conversations and sorted each into one of two groups: the right passage was never retrieved, or the right passage was retrieved but the model answered incorrectly. The split was roughly 70/30, with most failures coming from retrieval. Many policy documents had been chunked mid-table, so the relevant rows were separated from their headers.

They changed the chunking strategy, added document titles to each chunk, and measured retrieval hit rate separately from answer accuracy. Answer quality improved without any model change. The lesson is that a single “accuracy” number hides where the problem is, so measuring each stage of the pipeline separately saves a lot of wasted effort.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/separating-retrieval-failures-from-generation-failures-in-a-rag-app/191586)
