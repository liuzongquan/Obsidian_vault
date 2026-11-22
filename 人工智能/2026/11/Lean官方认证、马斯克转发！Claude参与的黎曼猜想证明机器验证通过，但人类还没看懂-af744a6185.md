---
title: "Lean官方认证、马斯克转发！Claude参与的黎曼猜想证明机器验证通过，但人类还没看懂"
source: "网易科技"
category: "人工智能"
score: 84
published: "2026-11-22T10:18:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTgyNTA0MQ==&mid=2650542528&idx=1&sn=8b7f643249d68c9cbcf00364e994c926"
tags: ["黎曼猜想", "Claude", "Lean验证"]
---

# Lean官方认证、马斯克转发！Claude参与的黎曼猜想证明机器验证通过，但人类还没看懂

Lean FRO与Mathlib确认Claude参与的形式化黎曼猜想证明通过机器验证，但人类尚未读懂证明。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTgyNTA0MQ==&mid=2650542528&idx=1&sn=8b7f643249d68c9cbcf00364e994c926)

## 内容

原创 辰辰 2026-11-22 10:18 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e65e3e55&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FCdZcFmcIataCm3dwLDSwiaT5HicjsOiaL3QPVBUsuG22MulMXVI7pNdUZiaVI6jHJyJ64RQic0Rib3pqF5VU2UDEnt2K4AJwmZUlic4Kek0VibV1ROw%2F0%3Fwx_fmt%3Djpeg)

数学家：正确，但没看懂。

![网易新闻科技](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf4ef99a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FCdZcFmcIatbvHRnmrhA0CCxca5fnrEzBcxVCw4YbNrajlrS6ib23ia6hycP6Xtx7peCHvGyopwEccXYBicSZCCwzrkwibmOpLSEr3V7P7pqicVGM%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

出品 | 网易智能

作者 | 辰辰

**11 月 21 日，两个和数学证明打交道的机构——Lean 聚焦研究组织（Lean FRO）和 Mathlib 倡议——发布联合声明，认定 Anthropic 数学家莱文特·阿尔珀格（Levent Alpöge）与 Claude 一起做出的黎曼猜想证明是正确的。**

这份声明解决了一个具体问题：证明在形式逻辑上有没有漏洞。它没有解决另一个问题：有没有人真正看懂了这个证明。后者，是接下来几年数学界要面对的事。

![Lean 与 Mathlib 社区联合声明页面截图「Lean verification of the Riemann Hypothesis」，2026 年 11 月 21 日，列出证明正确的四条标准](https://wechat2rss.bestblogs.dev/img-proxy/?k=08d8ab36&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FCdZcFmcIatYnsutwQxpI8TKeiaNlTZWppHcG9tebOIovakh4eYwChdSOHHo5oWYkbBtb9sVLzUpBPcISVglia0M5jlxdmibC1UoZia9cEh7f7Go%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![章节 01](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b6cb8cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatYcgiavz2Fo5uJMJGeWWGkDzBCowrdh5vC5O4icVTI3m5QqiaeLp1EP0noOHItics0Tp3GJKhRbHQrWDEGr9iby6ZFHzYp65gtx8f50%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Lean认证了什么**

先看这份声明本身。它的结论只有一句话：“我们完全相信阿尔珀格关于黎曼猜想的证明是正确的，并祝贺他取得这一成就。”

支撑这句话的，是它列出的四条标准。

第一条，证明所针对的“黎曼猜想”这个命题本身是正确的。这个命题已经收录进 Mathlib 数学库，经过 Lean 和数论方向专家的审校。

第二条，阿尔珀格的代码库能正确编译。声明称，已经有数十人复现了同样的原始证明导出文件，代码库编译无错误、无构建失败。

第三条，代码证明的确实是黎曼猜想，而不是某个长得像它的命题。社区专门加了一个文件，把黎曼猜想的命题单独隔离出来、只引入 Mathlib，再用两个相互独立的工具去比对，两份工具都确认：阿尔珀格库里证明的定理，就是 Mathlib 里那条黎曼猜想。

第四条，这个 Lean 证明本身有效。导出的原始证明经过了多个证明检查器的核验，包括 Lean 官方内核、con-leche 和 con-ron 检查器，以及第三方用不同编程语言实现的几个独立检查器。声明特别提到，con-leche 和 con-ron 这两个检查器带有一套相对集合论的形式化证明，证明它们“不可能接受一个错误的证明”——这一步是为了回应“Lean 自身的逻辑会不会有漏洞被证明钻了空子”的担忧。而且这些检查是在一份“惰性导出”的证明上跑的，不接触原始证明源码里可能藏着的恶意代码。

阿尔珀格发布的东西，和传统数学论文不是一个形态。他没有交出一份人可以逐行读的证明，而是交出了一个 Lean 代码库：约 1700 万行代码，分成 14 个压缩包，17.5 万个文件，合计 239 MB。机器生成的散文版本据说超过 25 万页，阿尔珀格自己形容那是“一堆没人读得动的东西”，所以他只放出了代码。

这件事有多快，可以从一个对照看出。10 月 15 日，陶哲轩在 Numberphile 的一期访谈里被问到 AI 会不会解决黎曼猜想，他的回答是：前沿 AI 公司“秘密投入的时间比披露的多得多”，但“仍然摸不到它”，真正的进展可能要“人类和 AI 某种结合”，到“2050 年前后”。35 天后，阿尔珀格的证明挂了出来。

![章节 02](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f631508&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatYWDmafIxqAWpqvxEFhZkzkkhW60CmZtcZCE8SJAS32VJK0UElGvKusmATaOgDdVeFTkH9hsJiaFPYR8vzxmAa8042mzQ6eEoH8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**数学家的态度：**

**正确，但没看懂**

![数学家陶哲轩肖像照，身着蓝色 UCLA polo 衫坐在写满公式的黑板前](https://wechat2rss.bestblogs.dev/img-proxy/?k=a4761146&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FCdZcFmcIatYgnDvQMCoppn2W7bZu3ILWZr9r705J0EYoL3y8J3kbtm0Izp7ibZoa31ny8u1qosJjgHSdftFdf0uUbKibPER24vfUv4QPFhguU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

机器认证给的是“对不对”的答案，数学家更关心的是“为什么对”。而在这个问题上，外界的反应高度一致：还早。

牛津大学数论家、菲尔兹奖得主詹姆斯·梅纳德（James Maynard）对《自然》说，如果这份证明完全通过检验，“这显然是数学史上的一座里程碑”，他也说“我倾向于认为证明最终会是对的”。但他把话说得很清楚：这份证明现在是一堆“人读不懂的 Lean 代码”，数学家要消化它，“得花很长时间”。他补了一句：“假设我们最终真的获得了相应的理解，这无疑会被视为数学结果里最顶尖的成就之一。”

![《自然》新闻页截图「Mathematicians astounded by AI and human-written proofs of iconic Riemann hypothesis」，2026 年 11 月 20 日发布、21 日更新](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cf6a7ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatYibqrA3zW9PWk7F3r4ejHRZ60VRHuD32hTNMVFJ4fv4wjc7PX7yvALLVmkCUKzjhtUic9TrGicmnnsoVvh4PHIN1c1ibGygfZYpibM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

和阿尔珀格合作过 Navier-Stokes 项目的纽约大学数学家特里斯坦·巴克马斯特（Tristan Buckmaster）说，现在这东西“疯狂地复杂”。罗格斯大学数学系主任亚历克斯·康托罗维奇（Alex Kontorovich）则说，先是 Navier-Stokes，现在又是黎曼猜想，“有一种灵魂出窍的感觉，我听见自己在说‘是的，黎曼猜想被解决了’，同时又完全理解不了这些词是怎么从嘴里说出来的”。

克雷数学研究所所长马丁·布里德森（Martin Bridson）的表态最克制。他说这是一次“具有历史意义的宣告”，但“从今天的宣告走到真正理解的那一步，旅程将是漫长而艰难的”。克雷研究所正是黎曼猜想这个千禧年难题的设奖方，奖金 100 万美元。截至发稿，黎曼猜想在它官网上的状态仍是“未解决”。

也有直接批评的。蒙特利尔大学数论家安德鲁·格兰维尔（Andrew Granville）对《自然》说，阿尔珀格发布的东西“是乱的”，他应该先把证明写成一份更清晰的书面说明再公布。他还把发布时间和股价挂上了钩：Anthropic 11 月 19 日刚在纳斯达克上市，估值一度达到 1.5 万亿美元，而证明在上市后第二天就放了出来。阿尔珀格自己在文档里回应过这一点，说“关于时机，有一种明显的、犬儒的解读，但那是错的”，还说“如果我能早点做完，我早就做了”。

![Anthropic 在纳斯达克上市现场合影，背景为 Anthropic 字标，讲台显示 Nasdaq 与 ANT 上市代码](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fb5c059&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIataDIY8LeWyxliaefOfy9sjbqdFokojtAbDpHicOWFTWCacaIaibN5eXoiaHz2hMQdjVNTPD3gvFQOibPp8cGywaiaIJ2f8Mo0lMGI9Lw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![章节 03](https://wechat2rss.bestblogs.dev/img-proxy/?k=4793be03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatb3X3Mav6c75v8cw47rpYqTxyCDUPYkevZG7ib3802V0YVribjnRUWS3oFafZapJC8ysj0cwRKfF1UA6Ajy2bDJJhceicybWwVXbY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**社媒上的两种声音**

社交平台上的讨论，大致分成追捧和怀疑两派。

马斯克转发了这条消息，用一句话概括了证明目前的意义：“黎曼证明（到目前为止）的用处，简单说，就是它把那些依赖它的数学定理从‘条件成立’变成了‘确定成立’。”他补了一句：“当然，这也是超级智能完成的又一件令人震撼的事。”

![马斯克（@elonmusk）推文中文翻译截图，谈黎曼猜想证明「消除了其他依赖该猜想的数学定理的条件性」](https://wechat2rss.bestblogs.dev/img-proxy/?k=f12d772c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatbj0bDic2z6SibO82PF2uQ6ziczLZMhiaPDu2Jlz8WRBqp41LfZV3zHoxfpibB332NJuicBs0AYFuT4WH3ob7LV2P4xUac6PeejHUoZM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一个专门做时间线梳理的账号把陶哲轩的预言翻了出来：10 月 15 日陶哲轩还说 AI 要到 2050 年才能解决黎曼猜想，结果只过了 41 天，阿尔珀格的证明就出现了。这条推文写道：“一位最受尊敬的当代数学家的一个二十五年后的猜测，昨天被证明错了大约 24 年。”

![@wstickievers 长推文中文翻译，梳理陶哲轩 10 月 15 日预测 AI 到 2050 年才能解决黎曼猜想、41 天后被推翻的时间线](https://wechat2rss.bestblogs.dev/img-proxy/?k=13bd092f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIataPnOOJdOQ9iauYfpSLm1JpSZEMBIrHmN5mCjricotz6FZaZ9wRqleXeJZKftmn1XFLK0gia7QvGEZxM6yAoNg08sbu3iavWngYF88%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

怀疑的声音集中在两处。

一处是关于“表述”——机器验证的，到底是不是黎曼猜想本身。有X用户提醒：“Lean 能验证证明，但不能验证你证明了正确的定理。”另一位说得更直白：“Lean 编译是这件事里最难被驳回的部分，机器验证的证明要么编译要么不编译。真正悬而未决的问题，是代码里编码的那个命题，到底是不是黎曼猜想。”这条质疑，联合声明的第三条其实已经正面回答了：社区专门用两个独立工具比对过，阿尔珀格证明的定理就是 Mathlib 里的黎曼猜想。

![@m_namakshenas 推文中文翻译，提醒「Lean 可以验证证明，但不能验证你证明的是正确的（一致的）定理」](https://wechat2rss.bestblogs.dev/img-proxy/?k=22392f4d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatacSSdaemxgXKdibYohhyAgAztuY293s6aTOVA4obheZ73fONsW4rCSkibUiaBoh2Fhiaic1E4FVpyq1xVt1USX6v5twoxvSL2cLJOc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

另一处是关于“检查者”——有人注意到一个细节，阿尔珀格用 Claude 做证明，而帮忙跑检查的 MIT 数学家安德鲁·萨瑟兰（Andrew Sutherland）用了 Claude Code，于是调侃这是“Claude 检查 Claude”。这条推文还追问：如果有人声称用别的工具跑出了“更好的 Lean 结果”，请贴出确切的定理和它依赖的公理，否则拿“更少的公理、不同的定理”说事，说明不了什么。不过联合声明的第四条写得很清楚，最终把关的不只是 Claude Code，还有 Lean 官方内核、两个带形式化证明的检查器，以及第三方用不同语言实现的检查器。

![@legend_yae 推文中文翻译，调侃「Claude checked Claude」，并追问更好的 Lean 结果需公布确切定理与公理](https://wechat2rss.bestblogs.dev/img-proxy/?k=794a9425&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIataeKibwro6iaPNBJtaeDB77AP7HcE9rnczDWGtlzkD4VOnEThgO7ufSGHwbDoGKs8Qu5ib1QgdevRZRAUUondgcfiaByX7icJDWr7XI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

还有一种更根本的怀疑，来自一位自称博士的用户：“独立检查器不是人。这份证明人类没法检查，那需要几个世纪的专业数学劳动。所以黎曼猜想已经不再是人类数学的一部分了。”他还补了一句，Lean 本身也可能有 bug，“今天全世界没完没了的网络攻击，让这种可能性变得可信”。

![@Ariel5618 推文中文翻译，称独立验证者不是人类、黎曼猜想已不再是人类数学的一部分，并提到 Lean 可能存在 bug](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e6278bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FCdZcFmcIatYJVia3DzEibHwzBLp6JkL2lWtCNnzkFXA2LsyTMcsPE2L1y5w7ibdor3RGXIm5KibJwYV0N0Gd9vPoxia213ic8lPARvmsiagHB6bM2g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

也有跳出来泼冷水的。一位用户提醒，这次认证不等于克雷奖——那个奖要求正式发表、同行评议和多年审查。“验证每一个步骤，和解释这些步骤，是两回事。”

![章节 04](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9f58f38&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FCdZcFmcIatYy6poTGzMHcyj9JBpKiauAY0KBDiccWcpfXrco7Ins3ET74iaicrupj7ib2LFJHvRzRJqLa57Xicv8pHAcHicj2sHNLSic9TnlY1t9qQk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**同一天，**

**一份纯人类的证明**

这件事还有个绕不开的对照。几乎在阿尔珀格发布的同时，斯坦福大学数学家、美国数学会主席拉维·瓦基尔（Ravi Vakil）紧急把一份纯人类的证明放到了网上，作者是意大利数学家亚历山德罗·玛丽亚·马苏洛（Alessandro Maria Masullo），940 页，零 AI 参与，前后做了 12 年。

按瓦基尔的说法，原本的计划是让斯坦福数论家布莱恩·康拉德（Brian Conrad）——马苏洛 2020 年在斯坦福的博士导师——再和马苏洛打磨一年，把论文写顺再公布。康拉德已经逐章检查这份工作两年多，还专门在罗马待了一个月帮马苏洛改稿。但阿尔珀格的证明一出来，他们决定不再等了，把现在这份草案直接挂上网。

瓦基尔写的措辞是“目前看起来不错”。康拉德也说验证还在进行中。也就是说，人类这份证明和机器那份一样，都还没有走完最终审查。

马苏洛在论文引言里写了一段话，被很多人在 X 上转：“如果这份工作要向任何一位对当下氛围的节奏和调性感到沮丧的数学家传递什么信息，那就是：我们还在这里。我们非常有活力。我们哪儿也不去。”

![马苏洛论文引言英文原文片段「we are still here. We are very much alive. We are not going anywhere.」，署名 Alessandro](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc498f4b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FCdZcFmcIatbM5qq076QFyZhnMt8Ez58A0Vd8EvTmh1R3hd94b9Dwhx2AaRjh7pYJICewVrEQU8kCQ2icm3iaEqJFBX7DYknJ9O0Yv2Iicv77v0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

一位 X 用户的评论把这种情绪点透了：Anthropic 的“公关机器”迫使一个真正的数学家把 12 年的人类工作未完成就倾倒出来，对比之下，一边是 4 页说明加 14 个压缩包的机器生成 Lean，一边是 940 页的黑板功夫。

![章节 05](https://wechat2rss.bestblogs.dev/img-proxy/?k=59f14693&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FCdZcFmcIatbOolibIia25b43sDl2o4OvicrFkAvfIqwSt6yiaPMZy7VCIeyEa3voLgVVfSmQxd1wn2l1jyiaIw19WJfRAcmnicsM2fTGtyOFEPRdE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**从“对”到“懂”**

回到开头那个问题：黎曼猜想到底算不算被解决了？

从形式逻辑上讲，Lean 官方认证给出的答案是“是”——至少这个证明的每一步机器都验过了，命题也对得上。但从数学这门学科的角度讲，答案还没落地。克雷奖的规则摆在那里：证明要正式发表，要经受至少两年的公开审查，要在全球数学界获得普遍接受。这个流程，机器替代不了。

梅纳德的话可以当作这件事的注脚：证明正确是一回事，理解它为什么正确是另一回事。阿尔珀格自己在文档里也承认，他“还没能掌握这个证明周边那一片巨大的数学”，他交给世界的是一份“完整的论证”，而不是一份他能讲清楚的解释。

至于网上流传的“证明黎曼猜想会摧毁加密”的说法，数学家阿隆·阿米特（Alon Amit）早在 2021 年就驳斥过：证明黎曼猜想给不出快速分解大数的方法，RSA 的安全性靠的是因子分解难，不靠黎曼猜想；比特币的签名用的是素数域上的椭圆曲线，同样不受影响。真正威胁现有加密的是量子计算，这也是为什么全世界已经在向抗量子算法迁移。

接下来的事，Lean 社区会继续一行行核对代码，而数学家要做的是另一件事：从这 1700 万行机器能读懂的证明里，把“人为什么能这样证”的思路提炼出来。阿尔珀格说，他的方法可以追溯到 Stepanov 方法，关键的多重性由酉群之间的一串 theta 提升提供。这话目前还只是一句提纲。

从“验证对”到“真正懂”，中间隔着的时间可能是数年。而这一步，机器还没有替人走。

**——社群推荐——**

***与前沿大脑同步在线，让思维时刻领先。***

***欢迎扫描下方二维码，加入你的科技同行圈。***

![社群二维码](https://wechat2rss.bestblogs.dev/img-proxy/?k=68446549&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatZibtpgOpA7dGfZqnrUxgCyQMctWTLpb5avQBEicOgyHNpvdvAuDdGRAiavtaoccJASgviamBqKX5yTgpDTHcIfKgMpoYwSWkRDP3Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

▲欢迎加入粉丝群▲

—— END ——

排版 | 北北    审核 | 北辰

![推荐观看横条](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf8d5ea7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FCdZcFmcIatYvQzWzvY7cLl2bn8AzVcttlOXdO3af7TcI96TYiaAIg5vRSDZB4HJMMAOAdNhUFNXJrMr9CVxexqWyCDsRJ2FfFw0EoNgPl4xE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![推荐阅读横条](https://wechat2rss.bestblogs.dev/img-proxy/?k=73121642&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIata2E2ZZd8tC212XI6WcRO5xpkic5TOpCWySvtISPLMib7oz7cuGVyltHeqib5iboQP3dnGfjNGAeBCA9G9fVy2S2Pr8XNgGqTrWFzw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=548cce8c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatZX0ELyYOr1UyTR8GCoHic2bFRj4AWnsCQp2bvfKp1nwZIKNSEzCTiaib0ibGBWTqJpPCjbKANEWn1e5QvhCzbr36wtbVlBYqFxCrg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MjM5OTgyNTA0MQ==&mid=2650542432&idx=1&sn=95c32137515d53780ce2e133852eb4fd&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d5f3574&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIatZNGnqUzGVcG4pxzF6CNia05AxtII6r84NsTR6lGtjBqI3WAzDHiaMLOoIpwGlQKL1NPxr3kFqzSibJZibbIsMwsbRNFwIcbycmV8c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MjM5OTgyNTA0MQ==&mid=2650542398&idx=1&sn=80534c2a4a821e22749659d96c8e597a&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=04b9f00f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FCdZcFmcIataVMsD2sMHjBtV8s7Y8jHygdYgaR0zGLibn7WXseJQvC9WFqQ0MK4xf0A2gz4o1L2km2KebAf00N2ZFk5gictv2fjpbt5nFq0aQM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MjM5OTgyNTA0MQ==&mid=2650541308&idx=1&sn=fe20e6e25b86b3bfcb95a815dd02ab22&scene=21#wechat_redirect)

![关注并星标网易科技原版动图](https://wechat2rss.bestblogs.dev/img-proxy/?k=3d7723f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FCdZcFmcIata4QjIlHxspYMIWpxJ8Q3zdLOTZKUVxH1Z3hrCHeqI7vpj58PvD6DuVbLNSI3maaes3RZrQr9A9QEgjCmn4asQBZZSplXyUo6A%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5425cb02&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTgyNTA0MQ%3D%3D%26mid%3D2650542528%26idx%3D1%26sn%3D8b7f643249d68c9cbcf00364e994c926)
