---
title: "Accelerate 1.15.0 — warning_once keeps adapter instances alive (measured)"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-17T07:17:48+08:00"
link: "https://discuss.huggingface.co/t/accelerate-1-15-0-warning-once-keeps-adapter-instances-alive-measured/191953"
tags: ["accelerate 1.15.0", "lru_cache", "内存泄漏"]
---

# Accelerate 1.15.0 — warning_once keeps adapter instances alive (measured)

用户实测发现accelerate 1.15.0中warning_once被lru_cache装饰会持有self，导致适配器实例无法释放。

[阅读原文](https://discuss.huggingface.co/t/accelerate-1-15-0-warning-once-keeps-adapter-instances-alive-measured/191953)

## 内容

Hello — a small memory finding on accelerate, shared here since we can’t open it on GitHub right now. We couldn’t find an existing report of it.

In accelerate 1.15.0, MultiProcessAdapter.warning\_once is decorated with lru\_cache (accelerate/logging.py, line 82), so the cache key holds self, and an adapter instance can’t be freed after its first warning\_once call.

Measured on 1.15.0 (Python 3.12, PartialState initialized): a fresh MultiProcessAdapter is freed on del + gc.collect() before any call — the weak reference goes dead. After one warning\_once call, the same sequence leaves the instance alive; the class-level cache is holding it.

Moving the once-only state onto the instance, or keying the cache without self, would let adapters be collected normally. Happy to run the same check against any proposed change.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/accelerate-1-15-0-warning-once-keeps-adapter-instances-alive-measured/191953)
