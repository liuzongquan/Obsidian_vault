---
title: "超级重磅！刚刚，Anthropic数学家宣布解决黎曼猜想，Lean源码已跑通，全球专家正在验算"
source: "AI寒武纪"
category: "人工智能"
score: 84
published: "2026-11-21T01:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520386&idx=1&sn=cf7755ba780f54cd9c5adcf5f8837f9a"
tags: ["黎曼猜想", "Levent Alpöge", "Lean形式化"]
---

# 超级重磅！刚刚，Anthropic数学家宣布解决黎曼猜想，Lean源码已跑通，全球专家正在验算

Anthropic数学家Levent Alpöge称与Claude合作给出黎曼猜想Lean形式化证明，待学界核验。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520386&idx=1&sn=cf7755ba780f54cd9c5adcf5f8837f9a)

## 内容

原创 心兰 2026-11-21 01:02 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7799c987&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FkJjlNiczXgKpE3loyG0TQoCZfibkN6gVKwBtaAycKBiamRibQjibAQyCmkQic3c9AiakNMZB2Rc2eKNJHqDKEGcticHfbsE06CibqorxgjeFd0xcafQY%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a40aea76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKpoTHj5jfpIuxiaQNHGUP9ATAeSHjDIrvabnXMiclIdaG9ZVq86gYKNEsg25WKMt5w695AibA6ynCGgG2icHZic5GOW7tCySOibswibiao%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

Anthropic数学家Levent Alpöge在个人主页宣布，他与Claude联手，成功证明了数学界最著名的千禧年难题黎曼猜想。

个人网站声明：

<https://alpo.ge/remark.pdf>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3ecaaf5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKrhb6E7XU0ibP4UY1yV5zkgWmk7b2KrWh0CLHbczwOwJiawyj6q1gIy2kKkmTMA6y3RVR02tGuYaMIhdJUqUgTcY5sSUx3jobykk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

困扰人类167年的数学圣杯，现在被完整的形式化代码攻克。

不仅是原始的黎曼猜想，Alpöge表示证明方法还可以直接推广到广义黎曼猜想，未来甚至能解决扩展黎曼猜想。

最关键的是，这项工作没有停留在理论草稿阶段。

Alpöge和Claude已经用交互式定理证明工具Lean完成了全部论证，代码没有任何未经验证的预设条件。

他在个人网站上直接放出了拆分成14个压缩包的完整Lean工程文件，供全世界数学家下载查验。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b4f7dc0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKpQyrbJY0G74EykkxricibrGdpuykvopotzrmRtTnb4eka8EQvQhelLKHjgiagou8xib0UiczhFwFd0oDPrqHJX1HZawQYxZMTqBXng%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

<https://alpo.ge/lean.tar.gz.part01>

...

<https://alpo.ge/lean.tar.gz.part14.>

只要Lean系统编译器跑通，代码没有逻辑错误，就意味着证明在形式系统内彻底成立。

很多读者会好奇，为什么没有看到几百页的长篇论文，而是直接扔出一堆代码？

Alpöge透露，Claude其实已经生成过一份完整的书籍版证明文本。

那份文档超过了25万页。

在Alpöge看来，强行发布几十万页机器生成的长篇文本毫无意义，那只会是人类无法阅读的信息泥潭。

因此他选择只公布可以通过算法检验的Lean代码。

他目前正在梳理这套逻辑，计划后续提炼出人类能理解的简化版本，并撰写正式论文向学界讲解。

在解题思路上，这次的核心突破来自于代数数论与自守形式的跨界融合。

过去数学家在函数域上解决黎曼猜想时，常使用斯捷潘诺夫方法，依靠几何上的重数来控制零点。

但在常规整数环上，数学家很难找到类似的重数概念，这相当于要对离散的整数做微积分求导。

Claude在关键时刻给出了突破口。

它建议通过链接一长串西塔提升，在自守形式的框架下模拟出代数重数的效果。

当求和长度为X时，Claude建议的西塔提升链条长度正是根号X。

Alpöge在手记中坦言，在冲刺阶段，Claude的技术表现完全超越了他，甚至让他在屏幕前目瞪口呆。

Alpöge在10月初找到了核心行列式的结构，随后与Claude展开了长达一个多月的高强度推演，一路推进到广义黎曼猜想的终点。

他在一个周日深夜完成了全部关键步骤，随后紧急联系了Anthropic首席执行官Dario Amodei，商讨成果公布的边界与合规问题。

今年AI在数学领域的爆发早有征兆。

7月，Alpöge就曾发布过Claude对雅可比猜想的求解方案。

9月，围绕OpenAI的一系列数学研究成果，纽大数学家Tristan Buckmaster曾与OpenAI就纳维斯托克斯方程等研究归属产生争议，Alpöge也身处讨论中心。

此前OpenAI在埃尔哈特猜想和西格尔论证上的进展，已经让Alpöge意识到，黎曼猜想正在逼近被攻陷的边缘。

黎曼猜想由德国数学家波恩哈德·黎曼于1859年提出。

它描述了素数分布的深层规律。

如果黎曼猜想得到确认，数论领域成百上千个建立在该猜想成立基础上的衍生定理，将瞬间全部被坐实为真理。

对于整个人工智能领域而言，这也是一个分水岭式的标志。

麻省理工学院数学家Andrew Sutherland曾经谈到过这种场景。

他表示，一个能够证明黎曼猜想的AI是令人敬畏的，如果这一天真的到来，数学家会不会丢掉工作，将是全人类最微不足道的烦恼。

目前全球数学界的目光都聚集在这14个代码包上。

人类是否真正迎来了纯数学体系的全面接管，机器给出的算力答案正在等待最终判定。

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：心兰

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=315b6c65&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247520386%26idx%3D1%26sn%3Dcf7755ba780f54cd9c5adcf5f8837f9a)
