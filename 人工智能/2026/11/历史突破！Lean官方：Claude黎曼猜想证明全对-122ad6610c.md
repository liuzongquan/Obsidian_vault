---
title: "历史突破！Lean官方：Claude黎曼猜想证明全对"
source: "PaperAgent"
category: "人工智能"
score: 88
published: "2026-11-22T10:25:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513911&idx=2&sn=11f6ca084f5bd4cbb5774fdfcf9c6749"
tags: ["Claude", "黎曼猜想", "Mathlib认证"]
---

# 历史突破！Lean官方：Claude黎曼猜想证明全对

Lean与Mathlib社区确认Claude参与的黎曼猜想形式化证明命题与推导均正确，并通过多重独立内核检验。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513911&idx=2&sn=11f6ca084f5bd4cbb5774fdfcf9c6749)

## 内容

PaperAgent 2026-11-22 10:25 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=33c73c95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBTawNeI3ic8c8YyLSRJsdjqu7bmgWgOfrOGO6doGOsWibhh5vX8SaJ3VEbFN8uBKQrZ9yBY3HjWF5ZcUCZ0lUDibjNoHHmljqiagM%2F0%3Fwx_fmt%3Djpeg)

历史性一刻！Levent Alpöge 发布与 Claude 共同完成的黎曼猜想证明之后，今天，Lean 与 Mathlib 社区联合认证：**命题表述和证明本身全正确**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f939374&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCo3zXibL1v9hQZnHknZSVz8LRyEV06mXdaGicY8A240aeXosvRckuACcnVljIcpQqPe5Iy5rzXZHrqSIeb8JM1OK0YcdupYcnck%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

马斯克直呼：超级智能取得的大突破！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c58825c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAk9AburDrnic0M192PnST4eYGmloWOHKroXXBVv7Uia4rxlv8zeXnF6p2VEIPUQ96sMBo8MODFPa7MDTXzSv7RViaLicZQE0BXV4k%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这里有一个图示解释X\_@Reena Lin，供任何想了解黎曼猜想的人参考：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2eacb8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwCyj8RsnYfEiaTucM75X52SfUN7ZYtPfgPenR0tRKJ0I7NjcSn9SnwdFdibvvWSnlknSNfIlR7gBwxB5u2Zn6nQWWbHH5A2ouc6Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## Lean 官方为何说全对：连过四道关

* **命题正确**：RiemannHypothesis 已由 Lean 和数论专家审查。
* **代码可编译**：MIT 页面记录 175187 个模块零错误，并复现相同证明导出。
* **没有偷换命题**：comparator 与 con-leche --compare 确认，证明结论与 Mathlib 命题完全一致。
* **证明可通过独立检查**：官方 kernel、nanoda、con-leche、lean4lean 等从不同路径接受证明。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=09f9f06b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCFVbcZEkmujFtEBgP6tg8PDG2s24T9gSX8WNkjB8t3eM7JVZcltdONH1b4JFnph45vMEJL33pL1HAdR0CGvDpkiciaV3xjzmtQ8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**Lean 中写下的目标命题成立，且其形式证明有效**。

## Claude 做了什么：人定方向，AI 打通技术链

Levent Alpöge负责寻找合适的数学情境，Claude 则在多个高度专业化的领域之间建立连接。原文给出的关键线索，是把 Stepanov 方法中的重数思想，转化为**链式 theta lift**。

* 对长度为 X 的 von Mangoldt 求和，Claude 建议的提升链长度达到 **√X**。
* 时间线从 10 月 6 日的 Stepanov 行列式，推进到 11 月 16 日的 GRH。
* 中间串联行列式、Iwasawa 塔、相对迹公式、Bessel 周期等工具。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=05f2159c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCBFIX5tFOsw88iaiadCiau2zVA0EKy4LMWGEXBYFLYhiaa8WZ795gBicOh5oXZuzItOyUxU3tz6zZW8WwAajp7w0hriahiaI4sqbpgTE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 真正的历史变化：证明正在成为基础设施

社区用证明地图将 175027 个 Lean 文件组织为 **2647 个簇、63 个主题**。它让超大规模证明第一次可以被浏览、搜索和按主题进入。

![RH Lean Explorer 原始预览图。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d60569d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAzRoYV4pKATW02bVt3icLeYy2QOv0B9pscq06YUmTWDcKiaSvKTjsy8iaiaic7yzFicWt7KUjGaIG8ib5TeGODfVxZNS0sCnBragU8QA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

RH Lean Explorer 原始预览图。

接下来，数学家仍要完成三件工作：**简化证明、解释新思想、把机器代码转化为人类知识**。

所以，这次突破不仅属于黎曼猜想。它更展示了一种新范式：**AI 不只给答案，还能交付可检查、可复用、可扩展的数学对象**。证明被核验只是终点之一，理解证明才是下一段旅程的起点。

```
https://leanprover-community.github.io/blog/posts/riemann-hypothesis/  
https://riemannhypothesissolved.com/#/
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a4c36ce7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513911%26idx%3D2%26sn%3D11f6ca084f5bd4cbb5774fdfcf9c6749)
