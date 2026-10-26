---
title: "OpenTofu 1.13 Lets Module Authors Reduce Unknown Values at Plan Time"
source: "InfoQ"
category: "行业资讯"
score: 60
published: "2026-10-27T05:26:00+08:00"
link: "https://www.infoq.com/news/2026/10/opentofu-1-13-unknown-values/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["OpenTofu 1.13", "unknown values", "plan时求值"]
---

# OpenTofu 1.13 Lets Module Authors Reduce Unknown Values at Plan Time

OpenTofu 1.13 新增 convert、assume 等函数，让模块作者在 plan 阶段为未知值提供类型和取值提示。

[阅读原文](https://www.infoq.com/news/2026/10/opentofu-1-13-unknown-values/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/opentofu-1-13-unknown-values/en/headerimage/header-1792823798248.jpeg)

OpenTofu 1.13 adds convert and assume... functions that let module authors give the planner type and value hints for unknown values, so more expressions resolve during tofu plan. If a value unknown during planning later violates a guarantee, OpenTofu reports an error during apply.

*By Mark Silvester*
