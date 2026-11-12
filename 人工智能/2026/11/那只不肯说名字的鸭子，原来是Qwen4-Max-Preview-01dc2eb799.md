---
title: "那只不肯说名字的鸭子，原来是Qwen4-Max Preview"
source: "AI异类弗兰克"
category: "人工智能"
score: 85
published: "2026-11-12T20:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2Njg0OTEyNQ==&mid=2247498108&idx=1&sn=a957da08a6306b15efdb8b340061392c"
tags: ["Qwen4-Max-Preview", "Qoder", "3D网页生成"]
---

# 那只不肯说名字的鸭子，原来是Qwen4-Max Preview

KOL实测Qoder平台匿名上线的Qwen4-Max-Preview，称其代码与前端审美、Agent长任务能力提升明显。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2Njg0OTEyNQ==&mid=2247498108&idx=1&sn=a957da08a6306b15efdb8b340061392c)

## 内容

原创 FrankGPT 2026-11-12 20:26 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5d75549&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F4KW1YfFgWQkibraTaGbpfdZRLypnKF4cq7GNLX3QicibpComnJ5lG82wXkuiaYY6G0PpPTvzLvYcMGRAAnsW90HUPnNm3zLmhQsxiciaguialUibCCE%2F0%3Fwx_fmt%3Djpeg)

Qoder生态进一步集大成

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6db73a34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQliaFTsXf2QXNj2qQrHMhRuM62s91TiaCjIHJemNqNSJ9XcHLJ1FwyuKC2b7MzF5xHEE6WHp1um78iaF6ISViacv1g7uefiaylecR9k%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

最近正好双十一周，没想到大模型圈比电商还要卷，本来想看看哪家折扣更划算。

昨天，上午十点二十四， Qoder 发了条公告，把那只匿名了四天的鸭子的名字总算说了出来。

**「Qoduck 今日出师，从现在起叫 Qwen4-Max-Preview」**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ac8006f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4KW1YfFgWQnapNYNlicc5aGy7qC92htLYFohTp90Z3UrXaRM4Z4do6ogX1s0UpKW3mXA302lLaLicCj4doEKsh5iaLiah41e4JO4w7JWruic3ZuY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

还没有正式发布，Qwen4-Max-Preview 先在 Qoder 里亮了个相。

四天前它上线的时候，模型选择器里只多了一行，没公司名，没参数，没版本号。

唯一确定的是免费，每天有额度，用完第二天恢复。

按阿里自己的说法，这一代重点强化了代码能力、前端审美，还有复杂的 Agent 工作流，另外原生支持图片和视频输入。

这几个词每年都在听。到底强在哪，得拿活去试。

这几天我把 3D 和交互场景挨个试了一遍。

## 01

## 看场景案例，很惊喜

先看第一件，又是我们经典的鹈鹕骑车问题，不过我这回把它改成了奶牛。

只写了一句——用 Three.js 做一个单文件的 3D 网页，一头卡通奶牛骑着复古自行车在乡间公路上骑行，用了不到30分钟。

Qwen4-Max-Preview 中间也会确定我还需要补充哪些细节，哪些需求，也会详细的问到，明显比上一代相比，做长任务更细致了。

出来是这个样子。

一头拟人化的奶牛蹬着车往前走，四条腿是 IK 实时算的，跟踏板同步。

低多边形的田野一直循环，白天、黄昏、夜晚能切，旁边还有一个控制台，车速和车架颜色随便调。

一句提示词能做到这个程度，有点超出预期。

第二件换个方向，不做单个物件，做一间房。

需求还是一句：用 Three.js 做一个可交互的 3D 办公室，能切开看剖面，能拖布局，有昼夜光照，能自动出平面图，最后能播一段三十秒的参观路线

出来是一间切开的办公室。

楼板压在底座上，墙体只留隔断，工位区、会客区、电话间各在各的位置，每一片上方都挂着标签。

玻璃隔断反着室内的灯光，角落有绿植，外面是夜里，远处几栋楼亮着窗。

切成线框，整间房变成一张透明的结构图，隔断、吊顶、管线一层一层都看得清。

点播放，镜头自己沿着一条路线走完三十秒，从工位区一直推进到会议室。

第三件挑了个难的，一个真实复杂产品的拆解。

需求：做一个可交互的 3D Mac mini，能翻过来看电源按钮，能开盖看内部，能放大到 M4 芯片。

外壳是拉丝的铝合金，倒角、接缝、侧面那排接口，位置和数量都对得上。

点 Find the button，机身翻过来，顶部那个圆形电源键亮起一圈金光。

点 Explode，外壳抬起，风扇、均热板、主板、接口一层层悬在半空。

点 Chip，镜头推到那颗 M4 上。

底下的按钮一共四个，Find the button、Explode、Chip、Assemble，点完还能装回去。

这三件做完，我心里有数了，它能做出来，而且做得不糙。

但能做出东西的模型不止它一个。所以最后一件，我换了个问法。

我没问它能不能做，我问它跟现在最强的那一档还差多少。

正好手边有能跑 Claude Opus 5.5 Medium 的环境，同一个提示词，两边各跑一次。

提示词只有一句，build the crossy road game。

都在浏览器里生成，生成完把 HTML 下载下来，本地打开跑。

仔细看的话 Opus 赢了，但差距不大。

这一局我认。

还有几件没细说。

一句提示词出的太阳系，行星按轨道走，镜头能拉近。

3D 桌面主页做成一张书桌，笔记本点开是介绍，手机点开跳到账号，信封点开能联系。

还看到一个有意思的社区案例。

Qoder 走 Local Headless / Socket 驱动 Blender，制作的高质感的 3D 像素苹果树植物标本，并且支持切换不同形态与季节风格。

## 02

## 在Qoder里用，更丝滑

这些任务跑下来之后，我大概摸到它的脾气了。

**一个是强在完整度。**给它一个能看见的活，它交回来的不是代码片段，是能直接打开的东西。

但要说它比现在最快的工具还快，那是假话。

海外社区这两天吐槽得很集中。最多的一条就是慢。

有人在 Token Plan 上实测，TPS 从 50 掉到 20，波动很大。

简单一句提示词，思考阶段能卡很久。复杂任务带上深度思考或者 Agent 循环，十几分钟到一小时都有。

慢不能全怪模型。这一版默认开着深度思考，档位拉到最高，token 吃得凶，速度自然下来。把思考强度降一档，会快不少。

**再一个是稳定性。**

同一批任务，有的很漂亮，有的明显不行。有人统计过代码的编译通过率，头一批十五个里只过了两个，后面好一些，但还谈不上稳。

这些我信一半。样本小，发布当天服务器还在挨打。但有一点我能确认，它没有宣传里那么神。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0eadd3a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4KW1YfFgWQmNAaiaFWUDz8SiavIx4Fia1YThqlQ7J6PuWFAgZXGMXoo3kHBkXdREnzv6aEibjv7JwuQO5QYAhia5HN2m9GH1jfY1jAyt6ibLpvAPE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Qwen4-Max-Preview 现在在 Qoder 全系开放了。

个人、团队、企业都能选，限时两折，计费系数从 0.5 降到 0.1，预览期到 11 月 25 日。官方说正式版不久后发布。

我的判断就一句。整块的活、能一次交付的那种，值得试。改一行代码、调一个按钮颜色，老工具更快。

别急着全量换过来。先拿一个能回滚的任务跑一遍，跑得不顺就把思考强度降一档。

双十一的折扣看了一天，这大概是今天最划算的一单。

不过我更感到欣喜的，是Qoder生态的进一步集大成。

![Qoder（A programming platform released by Alibaba）_Baiduwiki](https://wechat2rss.bestblogs.dev/img-proxy/?k=7942cba4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4KW1YfFgWQmj8o8aiaEd03Xul8k8HB0VHxbdBEgjlV3icyYPBbRNvQYGUulRUGcoSIptdZKxCicficRIPOMYLiaAU9TGoEWGJowLicaiaf64jPoovI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

好的模型，同样需要更好的模型基座和架构设计来支撑，才能够进一步放大价值。

更游刃有余，更多创造的可能性，也许就可以从在Qoder里打开Qwen开始……

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75fcc934&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4KW1YfFgWQkdDE8hWcMU21SfShJxpwicjIpJyJcsaE9DVFMLGbKq9X93HoMjTrxzzibVjQe3rDNfkaGU1Imft1jf6Sr9NWKQfdDaUek36Mbn8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6db73a34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQliaFTsXf2QXNj2qQrHMhRuM62s91TiaCjIHJemNqNSJ9XcHLJ1FwyuKC2b7MzF5xHEE6WHp1um78iaF6ISViacv1g7uefiaylecR9k%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

**朋友圈会发一些具体的案例和商业化日常～**

**AI交流，欢迎加我本人微信：FrankGPTs**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7ee0f2b2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2Njg0OTEyNQ%3D%3D%26mid%3D2247498108%26idx%3D1%26sn%3Da957da08a6306b15efdb8b340061392c)
