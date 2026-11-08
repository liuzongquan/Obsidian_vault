---
title: "Cyber Kimura Boundary Proof — Seeking Independent Technical Feedback"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-11-08T23:17:32+08:00"
link: "https://discuss.huggingface.co/t/cyber-kimura-boundary-proof-seeking-independent-technical-feedback/191570"
tags: ["授权连续性", "AI Agent", "开源实验"]
---

# Cyber Kimura Boundary Proof — Seeking Independent Technical Feedback

开源Python参考实验Kimura Boundary Proof，用23个测试检验AI Agent在授权撤销后是否仍能执行动作。

[阅读原文](https://discuss.huggingface.co/t/cyber-kimura-boundary-proof-seeking-independent-technical-feedback/191570)

## 内容

I’ve released **Cyber Kimura Boundary Proof**, an open-source Python reference experiment exploring authorization continuity in AI-agent workflows.

**The question:** Can an AI agent still execute an action after its authorization has been revoked?

The project contains 23 tests, 15 mutation checks, and four reproducible evidence examples covering execution-time revocation, simulated identity and scope binding, and check-to-commit races.

**Try it yourself:**

```
git clone https://github.com/natalia-minkova/kimura-boundary-proof.git
cd kimura-boundary-proof
python3 evaluate.py
```

Requires Python 3.12+ on a compatible Unix-like system. No API keys or third-party Python packages are needed.

This is a synthetic reference experiment, not a production security tool or an automatic scanner for external agents.

I’m looking for independent developers willing to reproduce the results and challenge the assumptions.

I’d particularly appreciate feedback on whether these authorization-continuity scenarios reflect real challenges in your agent workflows.

GitHub: [GitHub - natalia-minkova/kimura-boundary-proof · GitHub](https://github.com/natalia-minkova/kimura-boundary-proof)

Thanks for any technical feedback!

2 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/cyber-kimura-boundary-proof-seeking-independent-technical-feedback/191570)
