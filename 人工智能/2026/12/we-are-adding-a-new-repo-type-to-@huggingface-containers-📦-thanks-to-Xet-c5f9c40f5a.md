---
title: "we are adding a new repo type to @huggingface\n\ncontainers 📦\n\nthanks to Xet, layers are deduplicated..."
source: "Julien Chaumond(@julien_c)"
category: "人工智能"
score: 78
published: "2026-12-04T21:35:29+08:00"
link: "https://x.com/julien_c/status/2128845651127480743"
tags: ["HuggingFace", "容器仓库", "Xet去重"]
---

# we are adding a new repo type to @huggingface

containers 📦

thanks to Xet, layers are deduplicated...

Hugging Face新增容器仓库类型，借助Xet按块去重可只上传变化的镜像层。

[阅读原文](https://x.com/julien_c/status/2128845651127480743)

## 内容

we are adding a new repo type to [@huggingface](https://x.com/huggingface)  
  
containers 📦  
  
thanks to Xet, layers are deduplicated at the chunk level. If only a small part of a layer changes (common in projects like vLLM and Pytorch), you re-upload only that small part.  
  
and thanks to our HF CDN, pulls from our registry are blazing fast 🔥

![Tweet Image](https://pbs.twimg.com/media/HYstYV-XMAA8zUK.jpg)

💬14🔄16❤️91👀5740📊33
