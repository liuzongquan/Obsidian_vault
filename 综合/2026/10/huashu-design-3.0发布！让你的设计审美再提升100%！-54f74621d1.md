---
title: "huashu-design 3.0发布！让你的设计审美再提升100%！"
source: "花叔"
category: "综合"
score: 72
published: "2026-10-23T22:24:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492594&idx=1&sn=5cfad5679528172d2161af7be1cab801"
tags: ["huashu-design 3.0", "设计Skill", "25802 star"]
---

# huashu-design 3.0发布！让你的设计审美再提升100%！

花叔发布huashu-design 3.0，重做外观生成逻辑，避免跨项目风格趋同，GitHub达2.58万star。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492594&idx=1&sn=5cfad5679528172d2161af7be1cab801)

## 内容

原创 花叔 2026-10-23 22:24 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cbd4f55d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWichjVnrbHXmI5cuUkzUkPlNO1meooqxfbmXvmMs68yOfy8gibV6ScYHeWGQnuPk08nrBcmFr2b9BicuficJz7Tkibqwv87NNuicJkk0%2F0%3Fwx_fmt%3Djpeg)

huashu-design 3.0 发布了。

![huashu-design 3.0 发布片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c0cfb47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSWibOKPytCKAK2AmSBaLNBrpngRlOicbrhtz6AdVntF82f3fgBnbHRteIypG3iab8XnFhQb7ic15KKpqvlFOsweluUAlM8ac5XrhLy0%2F640%3Fwx_fmt%3Dgif)

发布片里的每一页设计都是3.0自己做的（片子是用前几天开源的huashu-motion剪的）。这一版我改了三轮，前两轮都输给了旧版，第三轮才赢。没用过的朋友先花一分钟看看它是什么，用过的朋友可以直接跳到后面。

## 它是什么

今年4月17日Anthropic发布Claude Design，我玩到了凌晨四点。但几天之后我发现自己再也没点开过它，不是它不好，是我宁愿让agent在终端里帮我干活，也不愿意打开任何图形界面。

于是我让agent把Claude Design拆了一遍（社区流传的系统提示词、品牌资产协议、组件机制），再结合我自己的设计探索写成一个skill，4月21日开源，叫huashu-design。

装上之后，在agent里说一句「做个XX的网站」「做份PPT」「做个App原型」，它会自己找素材、出HTML，交给你网页、可点击的原型、能导出可编辑PPTX的幻灯片、动画或信息图。需求说不清也没关系，它会先摆三个方向的真实设计让你看着选。

发布9个小时1600多star，一周9k，6月发2.0的时候是16k。到今天（10月23日）是**25,802个star，2,874个fork**。

![huashu-design star 曲线](https://wechat2rss.bestblogs.dev/img-proxy/?k=79430f9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW8BibbBFia4SWrd6DapuYW074ZZVw7adpSLcSgW0lINeJvVUKk0RQLje8TBxz2mhINb0CZUf8F5h63bbMCDF2ic75cr5QyV2FjoO8%2F640%3Ffrom%3Dappmsg)

能装skill的agent基本都能用，MIT协议，商用也免费。

## 2.0留下的问题

2.0治的是「无聊」：v1做什么都收敛成米白底加大量留白，2.0改成三套逻辑并行（秒数轮盘随机抽风格、现实参照借获奖作品、最佳设计师从头想），三个方向拉开了。

但用了四个月，我发现了一个新问题：**单个项目看都不错，放在一起却长得像。**

暖纸底、衬线标题、一个陶土色点缀，这套外观在我的项目里反复出现。我回头查了旧版跑的测试题，5组里有3组三个方向撞了色、撞了同一个外观家族。根子在skill里原来写着一条默认外观，暖奶油底加衬线加陶土色，这是Claude家族的长相，也恰好是我封面和橙皮书的系列风格，结果所有题材都往这儿靠。

## 改了三轮

我定了4道固定题（落地页、众筹PPT、信息图、App原型），改前改后各跑一遍，打乱顺序贴成一面墙，我自己盲选。

**第一轮，新版4题只赢了1题。**那一版要求每个方向都有一个大隐喻，结果页面被做成了道具：众筹PPT做成一张借书卡，或者一整页高饱和撞色色块，App整个套进地铁线路图。

![第一轮：借书卡、撞色书架格、建筑剖面图](https://wechat2rss.bestblogs.dev/img-proxy/?k=9aa783cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW85Pzzh2Dp4SNPZdj5ss9rvJBMAmFAUVMhC6uajOEoGHPicFnCED49PXPAQt3yB5d4qK7kLLTKD4XVibNojLYyib7Vurdgs78MMGM%2F640%3Ffrom%3Dappmsg)

我当时说剖面图那版不错，另外两个「风格又过头了」。

**第二轮，2题全输。**这一轮我加了一份「2026年AI默认外观清单」和几道护栏，想把agent从常见长相里赶出来，结果三版一起变成浅冷色、整整齐齐。

![第二轮：三版都太规整](https://wechat2rss.bestblogs.dev/img-proxy/?k=872477fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8qfVQeKZU6xM4VibbmwRicvYibCuzts6rZ3zs42WcsMSX1QVBcVPbPtp0oX6PurxHic83979FLNYqlCKdvOC4KrBiaXr0mmiajQdWGw%2F640%3Ffrom%3Dappmsg)

我的原话是「其实都一般，主要是太规整，太无聊了」。更打脸的是，我在旧版里认可的深色卡片加杏橙点缀、暖纸加原研哉留白，恰好就是被新规则劝退的。

**第三轮，2题全赢。**我把方向倒了过来：**加选项，不加禁令。**多出候选、给agent看得见的样张、让它真的去看参考作品，禁令一条不加。盲选完我说的是「我觉得这次明显变好了」，这一版就是3.0。

说起来这个教训挺反直觉的：你告诉agent不许做什么，它会躲到最安全、最整齐的地方去；你给它更多看得见的东西，它反而敢。

## 3.0到底改了什么

写到这里我嫌手上的案例不够好看，又用3.0新跑了6道题，网页、App、PPT各两道，每道一句话需求，方向是agent自己挑的，我没插手。

**一、先出六个候选，再挑三个做成真稿。**三套逻辑各出两个候选，先画缩略图，挑够好、彼此不一样、又不撞你最近项目的三版做完整设计。

「给葛饰北斋的《富岳三十六景》做一个线上展览网站」这题，三版分别是Rijksmuseum官网式的暗场展厅、田中一光式的三角窗、民国书衣式的题签框。体检报过一次撞车：两版首屏都用了《神奈川冲浪里》，它就把暗场那版换成了《山下白雨》：

![北斋线上展首屏](https://wechat2rss.bestblogs.dev/img-proxy/?k=7eb95ab4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWibUiccg8nsuWK20mB2frus1XobiccXFmmcJPjNOagUH94tM5DKrRC2gFyV69mI3VfWD2qGrGRyaqmBA4VtibK9RZGyIYy3U18lJX4%2F640%3Ffrom%3Dappmsg)

往下一章讲普鲁士蓝，依据是大都会博物馆的光谱研究：

![一种进口的蓝](https://wechat2rss.bestblogs.dev/img-proxy/?k=9dd624a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWibDUMtiaKsqPAHibcol0PKXRN8BSESsmM8HZ7ZdF8UH5BAl0reibicocSibXSfwl9Xpl7eGQHPwK5MxicxAIO4Z5YS6adk9tibGosZCrA%2F640%3Ffrom%3Dappmsg)

全46幅都来自芝加哥艺术博物馆和大都会的开放馆藏：

![全四十六幅](https://wechat2rss.bestblogs.dev/img-proxy/?k=e113f25b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWib64DibCtFsjMvPo9SaKz9yAlZ6HHUHLRs0VDP7yZ7vDMKicCvichMxemFQ3BpKZNOcOtd0tUbB6XJtpYUcNeDDo2vHIkBxxfoAVA%2F640%3Ffrom%3Dappmsg)

**二、现实参照改成同媒介，而且先截图。**做App就找获奖App，新加的ref\_board.py会把参考作品截成参考板，agent亲眼看过再动手。「做一个观鸟记录App的原型」这题，它找的是拿了2025年苹果设计奖的CapWords：

![参考板：CapWords](https://wechat2rss.bestblogs.dev/img-proxy/?k=a0678c77&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW9hAlCTSUeiaicVJIOFZAJPoLddhdtl1kg3SW8GmlzsRklibT8Rd7iaYYueibzWeqtHlJIEpQygicEpngNq8YDMzOrGT9ib6Vg57TH5pI%2F640%3Ffrom%3Dappmsg)

借来的是「从照片里撕下一张贴纸」，每只鸟都从Wikimedia的真实照片里分割出来，贴进一年的本子里，叫声波形是拿真实录音算的：

![鸣迹：听到一只鸟，撕下一张贴纸](https://wechat2rss.bestblogs.dev/img-proxy/?k=5897a6da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWibfw3NIKzlMZDuTwrAxDYGkrLywaJIvlbbUiaUfe2sd27UtAMFwf2ZT5xN2wrn4nVg41fnb6jpoW2iboylmOCZZrgrT9RYLxOZc0%2F640%3Ffrom%3Dappmsg)

**三、风格库从60种扩到84种，每种都有一张样张。**新增App 12种和中文与东亚12种（吕敬人、宋刻本、民国书衣、上海摩登、香港街招、杉浦康平……），agent先看到做到位是什么样，再动手。

![中文与东亚12种风格样张](https://wechat2rss.bestblogs.dev/img-proxy/?k=470a81f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW92WGMlhAMs6KghDuiax2icvFVU0j9UKNUIyWP8uKwzibNr1sTC6nTKM1ayUbUfrzwgcfyRTCvqzE9sJFvOKq3dCTUX0VtmPLkfwU%2F640%3Ffrom%3Dappmsg)

「做一个家常菜谱App」那题，秒数轮盘恰好抽到吕敬人书籍设计，最后做成了一本菜谱：一道菜一页方子，切口旁边留一条旁注栏，写「擦干再煎才不溅油」「老抽只要几滴」，朱砂只给「开做」这一方印：

![今晚吃啥](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b3a4853&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW9O14drBCIsphDYZiaYSaZN3hfeISlNIR3IDlr9OEYiaxWTgLNpaHXOEHjvoibsdBgOJ0jEI1j3qibLkMjRgoviaq3rstjYcmXyvOiac%2F640%3Ffrom%3Dappmsg)

讲《千里江山图》的讲座PPT走的是另一套逻辑，最佳设计师Abbott Miller式的暗场展柜，暗底取的是绢地最暗处的颜色。封面底下那条细长的位置条就是整卷缩略图，框出这一页在11.9米长卷的哪一段：

![千里江山图讲座封面](https://wechat2rss.bestblogs.dev/img-proxy/?k=c85a2485&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWibTxoBia719Bh5ianSwA4c19YZyj6bkqOEhTYicSeXwbwMB6IsaHTFKfchcqeicQvWOpf3ZffNEEsgcVaBYZskk6hiaVJQdGcW9sQDI%2F640%3Ffrom%3Dappmsg)

往后讲画有多大、「希孟年十八岁」、小如豆的人物和石青石绿：

![一张多大的画、希孟年十八岁、小如豆、颜色来自石头](https://wechat2rss.bestblogs.dev/img-proxy/?k=051af15e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWicVeBPNNcArtJ7txs2TibvrbibHkpprxopzbK1oibvPUXAJ1Jk792J5SkWZAW0uxsPAVxbFzeNLo2h9Gr13b1JoFOUhibxvQ5ADbdo%2F640%3Ffrom%3Dappmsg)

**四、App原型改成有构图的展示板。**一排等大的手机本身就无聊，上面两个App都是错落排的，第三轮赢的植物App也是，这张我觉得还可以：

![绿拇指：把植物当成会呼吸的生命体征来读](https://wechat2rss.bestblogs.dev/img-proxy/?k=0169d3ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8g6636ShfSxGzdUWVvQOS5xB8FhbI97suvefI8KB1fQVuP8KcbicVwp1R7oW4MXtPqbnxibOaabAgFJpTzfkgiaTNnGbXiaOZLACs%2F640%3Ffrom%3Dappmsg)

**五、越用越懂你。**这是3.0新加的一套本机记录，只存在你自己电脑的`~/.huashu-design/`里，不上传：

* 经验：开工前带出你说过的品味原话，收工时记下值得记的（会先告诉你）
* 外观账本：每次交付记一笔长什么样，下个项目主动避开
* 设计体检：design\_lint.py只量能核对的事实，裂图、字太小、对比度不够是红灯，三版是不是换皮、和最近的项目撞没撞也能查，好不好看它不打分

这次外观账本看到我最近6个交付里5个是无衬线标题，菜谱挑了宋体那版，北斋展的巨字也换成了宋体。

发布后我拿它做了自己的旅居档案（三年里所有旅行照片的地图），选的是葛西薰式的白纸明朝体长卷，开头一张卫星地图串起所有旅程，往下一段旅程一章：

![旅居档案](https://wechat2rss.bestblogs.dev/img-proxy/?k=76a2bb36&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8EJ20OxtbEQiaw32lrZdtLMjE3bLtnCib6dMNtl7kIQXR2LHnF60XJ9mKlStpzP7EU11JjE4ChnQ6jN1356LJkTqt0kVLibM8Mx4%2F640%3Ffrom%3Dappmsg)

选完我顺口说了句「尽量不要遗漏」，它就记进了经验：个人回忆类档案照片要全，而且注明只适用于照片档案，不外溢到产品界面。

**六、事实还是先核实。**这是2.0就定下的规矩。韦伯望远镜那题，初稿把一篇研究里的「数量多约100倍」读成了「亮100倍」，被另开的核查agent对着原文抓了出来。黑洞这份科普PPT也一样，每页右下角都标了出处：

![黑洞的照片是怎么拍出来的](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce9b5e51&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWibvcibt864YsfzicWer8eHgOL3DZu1hQdmRYvSa7WYWic0BF8Fn2A4DbWibiaSrhicF9B6p7aZxTLK9vEmGdUB3WGZ1JpWpic1HiaocBXw%2F640%3Ffrom%3Dappmsg)

另外SKILL.md从593行压到215行，按网页、PPT、信息图、动画分模块按需读，顺手修了PPTX导出丢字的bug（#56）。

## 怎么装

没装过的：

```
npx skills add alchaincyf/huashu-design
```

装过的，重新跑一次上面这行，或者在huashu-design目录里`git pull`。新脚本要用Python版Playwright和Pillow，没装的话相关检查会跳过，不影响出设计。

GitHub：<https://github.com/alchaincyf/huashu-design>

3.0其实也不算完，好不好看最终还是你说了算。用了觉得哪里不对，欢迎在评论区或GitHub issue里告诉我，下一版接着改。

如果你觉得有用，帮我点个赞、转给身边要做设计的朋友，关注一下，下一版出来我第一时间写。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9946248a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8ibIO0GFPDia1SU99XgstovkIXvOdZGsV2GRXUU2WcUSd8F2adBGjibZMVQFVe9X5AYMic0MCRRDmcOd7ia3iaGNt1juCdOE1evaMzw%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8f346218&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247492594%26idx%3D1%26sn%3D5cfad5679528172d2161af7be1cab801)
