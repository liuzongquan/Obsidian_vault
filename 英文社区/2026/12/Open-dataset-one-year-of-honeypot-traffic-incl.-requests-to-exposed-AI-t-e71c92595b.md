---
title: "Open dataset: one year of honeypot traffic incl. requests to exposed AI tools"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-12-01T15:35:29+08:00"
link: "https://discuss.huggingface.co/t/open-dataset-one-year-of-honeypot-traffic-incl-requests-to-exposed-ai-tools/192913"
tags: ["蜜罐数据集", "Ollama", "MCP server"]
---

# Open dataset: one year of honeypot traffic incl. requests to exposed AI tools

作者开源一年蜜罐攻击流量数据集，含伪造AI工具收到的Ollama请求与MCP握手记录。

[阅读原文](https://discuss.huggingface.co/t/open-dataset-one-year-of-honeypot-traffic-incl-requests-to-exposed-ai-tools/192913)

## 内容

Just released Bear Builds Honeynet: a year of real attack traffic to one decoy VPS (Nov 2025 to Nov 2026), scrubbed and open under CC BY 4.0.

9.8M events from 58k IPs: SSH, MySQL, VPN logins, web panels. For the last four weeks I also ran fake AI and dev tools. Ollama got 24k requests. The MCP server got 63 handshakes and zero tool calls.

JSON Lines + Parquet here, DOI on Zenodo: [firstlightdog/bearbuilds-honeynet · Datasets at Hugging Face](http://huggingface.co/datasets/firstlightdog/bearbuilds-honeynet)

Happy to answer questions about how it was collected or cleaned.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-dataset-one-year-of-honeypot-traffic-incl-requests-to-exposed-ai-tools/192913)
