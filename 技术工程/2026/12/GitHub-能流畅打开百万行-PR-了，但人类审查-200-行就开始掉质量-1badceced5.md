---
title: "GitHub 能流畅打开百万行 PR 了，但人类审查 200 行就开始掉质量"
source: "InfoQ 中文"
category: "技术工程"
score: 70
published: "2026-12-06T10:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298717&idx=3&sn=18dde4a633250199b85fac8104c1667e"
tags: ["GitHub Copilot", "Diff界面", "百万行PR"]
---

# GitHub 能流畅打开百万行 PR 了，但人类审查 200 行就开始掉质量

GitHub重构Copilot应用Diff界面，可流畅打开2200文件百万行PR，并指出人工审查超200行质量下降。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298717&idx=3&sn=18dde4a633250199b85fac8104c1667e)

## 内容

InfoQ 2026-12-06 10:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=41b5f533&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNhdUrSHBUj9RHa0UumeTNfHJmc9URAKO4c9Gia847gJFBIAicmO86RI9Pd4WoYe4YYIQ9Cic6z6ib00HXIfialoUdoz7ibjzTUln6iads%2F0%3Fwx_fmt%3Djpeg)

GitHub 重构 Copilot 应用的 Diff 界面，让百万行 Pull Request 也能流畅打开。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Daniel Curtis

译者 ｜ 田橙

GitHub 工程团队发布了一篇 详细文章，介绍其如何重构 GitHub Copilot 应用中的 Diff 界面，使其能够打开包含 2200 个文件、超过 100 万行变更和 400 多条行内审查评论的 Pull Request，而不会让代码审查变成漫长的等待。

文章由首席设计工程师 Alberto Gimeno 撰写。当前，AI 编码智能体生成 Pull Request 的速度已经远超审查人员的消化能力，瓶颈也从编写代码转移到了阅读代码。

这次重构的核心，是不再假设 Pull Request 是一个完全统一的列表。在给定字体大小的情况下，代码行的高度是已知的，因此可以预先计算其几何布局，并且无须反复重建。评论则不同。Markdown 正文在不同宽度下会以不同方式换行，`<details>` 区域可以原地展开和折叠，回复编辑器会随着用户输入而增高，图片也会在加载后改变高度。团队没有强迫一个支持可变高度的虚拟化组件同时处理这两类内容，而是将文档拆分成两个相互独立的区域：

```
总高度 = 确定的代码高度  
+ Σ 动态区块的有效高度  
+ 滚动留白
```

动态区块根据其身份（文件、行和所在侧）而不是像素位置进行标识，并通过一个指纹跟踪内容、展开状态和测量宽度。系统会在浏览器空闲时进行一次集中测量，批量读取已经挂载的区块，测量范围限制在视口前后约 2400 像素以内。布局修正会锚定在读者当前查看的内容上，因此界面不会在用户主动滚动时与其争夺位置。

Gimeno 坦率地谈到了团队早期犯下的一个错误。团队最初的想法是为每个区块配置一个 `ResizeObserver`，再将测得的高度写回布局。这会形成典型的反馈循环，其成本随着已挂载区块数量的增加而不断上升。最终上线的设计保留了 Observer，但默认只用它标记需要重新测量的内容，而不直接写入高度。只有当用户切换 `<details>` 的展开状态或展开回复编辑器时，系统才会有意采用与帧同步的例外处理，使下方代码在同一帧中完成移动。

这项工作建立在 2026 年 4 月的一篇文章 之上。负责 github.com“文件变更”界面的团队此前报告称，在统一视图中，每一行 Diff 过去大约需要渲染 8 个 React 组件和 10 个 DOM 元素，随后团队将这两个数字都减少了约一半。

GitHub 自己的 堆叠式 Pull Request 已于 2026 年 7 月 30 日进入公开预览阶段，明确用于应对 AI 生成的巨型 Pull Request。一篇 DEV Community 文章 援引 Microsoft 的研究称，当 Pull Request 超过约 200 行时，审查质量会急剧下降；与 Copilot 应用的百万行测试用例相比，这个数字几乎只是个零头。

第三方工具也开始从代码审查侧填补这一空白。Graphite、Pullfrog 和 CodeRabbit 分别采用了不同方式应对智能体时代的代码审查。Codegen CEO Jay Hack 认为，新时代的赢家将是那些围绕一个事实重新设计工作流的团队：如今的瓶颈已经不是编写代码，而是审查代码。

团队还介绍了围绕此次重构建立的测量循环。该界面内置了用于检查自身不变量的永久结构化探针，并以一个合成的超大型 Pull Request 固定样本为基础，在 CI 中作为性能预算运行。一个自动化程序还会按照预设流程驱动真实的桌面应用，分别进行冷启动和热启动测试，使智能体能够读取保存在磁盘上的日志，在无须任何人操作键盘的情况下发现性能回退。Gimeno 在文章结尾对所有以代码审查为工作的人说道：打开你手头最糟糕的那个 Pull Request。

原文链接：

<https://www.infoq.com/news/2026/11/github-pull-requests-rebuild/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[印度码农神话破灭？AI逼停20年“免学费包分配”软件学院：他们找不到工作了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298691&idx=1&sn=2668b39f970d89129ebed6baa7daa38a&scene=21#wechat_redirect)

[“融化互联网”倒计时！5100枚中本聪时代比特币连夜出逃、八大巨头紧急联署，全网99%加密锁面临大修](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298664&idx=1&sn=90773bbd64c10846545265bbf6209cb1&scene=21#wechat_redirect)

[机器人开始自己改代码了！港大罗平团队成功率提升近40%，超越 GPT-6 Astra](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298591&idx=1&sn=8f1411f177e3b0fad91fdf4b259fc2d7&scene=21#wechat_redirect)

[突发！Anthropic、OpenAI等八大科技巨头罕见联合声明，HTTPS、SSH背后加密方法恐被破解](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298540&idx=1&sn=29abb55a789a2b9ea655d6928ce81972&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=92330927&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D5)

[阅读原文](https://www.infoq.cn/article/2lD2HAAcxyIiD3tkx6KI)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0654a093&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298717%26idx%3D3%26sn%3D18dde4a633250199b85fac8104c1667e)
