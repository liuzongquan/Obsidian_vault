---
title: "重磅！刚刚，Lean官方盖戳认证：Anthropic数学家「黎曼猜想」证明完全正确"
source: "AI寒武纪"
category: "人工智能"
score: 88
published: "2026-11-22T01:42:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520399&idx=1&sn=ccb6564f48e1abd722b522c021fb0a0d"
tags: ["Claude", "黎曼猜想", "Lean认证"]
---

# 重磅！刚刚，Lean官方盖戳认证：Anthropic数学家「黎曼猜想」证明完全正确

Lean FRO与Mathlib社区联合确认，Alpöge与Claude合作完成的1700万行Lean黎曼猜想形式化证明完全正确。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520399&idx=1&sn=ccb6564f48e1abd722b522c021fb0a0d)

## 内容

原创 心兰 2026-11-22 01:42 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a61fdbb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkJjlNiczXgKrDfbMzQ2PSfm1UTA3hqzia1ia8GsXqYopajwKkQgX84KTQEL5U0835otLARIV0AsXt00x5E5OPicJ0SJXwpQznNicKkEsy3vvicgFs%2F0%3Fwx_fmt%3Djpeg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

昨天Anthropic数学家Levent Alpöge在个人主页宣布，他与AI模型Claude联手解决了数学圣杯黎曼猜想，同时发布了一个包含 1700 万行代码的 Lean 代码库，宣称完成了对黎曼猜想的Lean的形式化完整证明

刚刚Lean官法盖棺定论，证明完全正确

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=732afba6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKrWo3Y5mAFchnq0NAibqMLnkLj69iaF3P9wxRqJLI8zLZjNfXp7b5fdXyhWxEgUVGYeia5gpvF9G3LXHvNdaZtYPyeGtENrprSP2M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

<https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4ec38e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKpnrU0f5j5XS4BSnI8rH0tBiaSy1ic23ewlMMKEIjTwv2NIfw5EXA4jlmPAHR0sLl91WFdpoeZAjTRDAC2pHiaCNmwRb63zSpHegY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

具体认证如下：

Lean FRO 和 Mathlib Initiative 发布联合声明：

他们对 Alpöge 的证明抱有完全的信心，正式确认这一证明完全正确。

代码库只直接依赖数学库 Mathlib。

在 Alpöge 发布代码后的一天之内，整个 Lean 和 Mathlib 社区迅速集结，动用大量资源验证代码的正确性。

最终，审查完全满足了四条硬性标准。

第一，黎曼猜想的命题本身没有问题。

代码中使用的黎曼猜想表述直接来自 Mathlib 库，早已由数论专家和 Lean 专家反复审查确认。

第二，1700 万行代码编译完全正常。

数十位研究人员各自独立完成了编译，全部顺利通过，没有报错，并且所有人导出的原始证明文件完全一致。

第三，代码确实证明了真正的黎曼猜想。

社区专门制作了一个独立文件，把黎曼猜想的命题单独拎出来，只调用 Mathlib。

随后，技术人员使用 comparator 和 con-leche 这两个独立工具，对这个命题与 Alpöge 代码库证明的定理进行比对。

两款工具一致确认，Alpöge 证明的定理与官方数学库中的黎曼猜想完全一致。

第四，证明逻辑在底层完全成立。

导出的原始证明文件被送交多个独立的内核检查器进行检验。

参与检验的除了 Lean 官方内核，还有 con-leche、con-ron，以及由第三方开发者使用不同编程语言编写的多个独立检查器。

其中，con-leche 和 con-ron 在集合论框架下自带形式化证明，确保它们绝对不可能接受一个错误的证明。这就直接排除了 Lean 自身底层逻辑漏洞被钻空子的可能。

同时，这些检查只针对导出的静态证明文件运行，完全规避了源代码中隐藏恶意指令的风险。

目前，Lean 官方团队已经向所有提供验证资源的社区成员致谢。

接下来，数学界将全面投入工作，搞清楚这 1700 万行代码背后究竟包含着什么样的新思想。

### 接下来是不是轮到理论计算机圣杯P/NP问题了？

P/NP问题（英语：P versus NP problem）是理论计算机科学中重要的未解问题。简单而言，如果问题的答案能够被快速验证，那问题本身是否也能被快速求解？

具体一点而言，快速指的是存在一种算法，可以与输入规模呈多项式时间的关系内计算出结果（这与耗时极长的指数时间等概念相对）。换言之，完成任务所需的时间上限是输入规模的多项式函数。那些能在多项式时间内被算法解决的判定问题类别，被称为“P”或“P类问题”。相反，对于某些问题，目前人类还没有找到快速求解的方法，但如果有人提供一个候选解，我们却能快速验证它是否正确。这类解能在多项式时间内被验证的问题类别，被称为“NP”（即“非确定性多项式时间”）。

P/NP的答案将直接决定：那些解法容易被验证的问题，是否也必然容易被求解。如果结果如目前学术界普遍猜想的那样（即 𝖯≠𝖭𝖯），那就意味着NP类别中存在一些问题，它们的解极易验证，但想要直接计算出解却极其困难（无法在多项式时间内求解）。

该猜想被公认为计算机科学领域重要的未解之谜。不仅是计算理论的基石，而且无论其最终证明结果如何，都必将对数学、密码学、算法研究、人工智能、博弈论、多媒体处理、哲学以及经济学等众多领域产生深远影响。该问题也是克雷数学研究所评选出的七大千禧年大奖难题之一，首个提供严谨证明的人将获得100万美元的奖金。

### 写在最后

我觉得黎曼猜想是一个真正的开始，标志着超级智能的真正的开始到来，我们真的生活在科幻当中了

未来10年人类真的有机会攻破一切癌症，量子计算，核聚变，就像马斯克说的人类可能只是超级智能的引导程序，这一切来的太快了。

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：心兰

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5b0d47e6&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247520399%26idx%3D1%26sn%3Dccb6564f48e1abd722b522c021fb0a0d)
