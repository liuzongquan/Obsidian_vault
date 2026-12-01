---
title: "Seedance的最强拍档，字节多模态版图完整了"
source: "AI异类弗兰克"
category: "人工智能"
score: 80
published: "2026-12-01T16:41:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2Njg0OTEyNQ==&mid=2247498658&idx=1&sn=699e6ada36b9cdd39da8fcc26f41a2eb"
tags: ["Seed Audio 1.5", "Seed TTS 3.0", "视频参考生成"]
---

# Seedance的最强拍档，字节多模态版图完整了

字节发布音频模型Seed Audio 1.5与Seed TTS 3.0，前者支持视频参考与6分钟长音频直出，后者支持80+控制标签。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2Njg0OTEyNQ==&mid=2247498658&idx=1&sn=699e6ada36b9cdd39da8fcc26f41a2eb)

## 内容

原创 FrankGPT 2026-12-01 16:41 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d619db3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQmLNTE1ticGGa8vbtREhX5sE7rBvykktV0WwtJVAUz9DzzR0F42Kt43O8RibUDibIEX6Owtn8toRs5KPzpobcT7zlVf8CohWibc8lo%2F0%3Fwx_fmt%3Djpeg)

Seed Audio 1.5、Seed TTS 3.0，都很强

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6db73a34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQliaFTsXf2QXNj2qQrHMhRuM62s91TiaCjIHJemNqNSJ9XcHLJ1FwyuKC2b7MzF5xHEE6WHp1um78iaF6ISViacv1g7uefiaylecR9k%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

AI视频模型的发展速度，已经到了一个非常夸张的程度。

但如果你真的用AI做过影视、广告或者创意动画，就会发现一个问题。

**画面已经进入了视觉通胀的时代，声音却依然是稀缺品。**

人物说话容易没有情绪，环境音没有空间感，配乐踩不到叙事节奏，到了后期，还要在好几个软件之间反复横跳。

最近这两天，字节跳动迎来两款音频模型的发布：

Seed Audio 1.5

新一代专业级多模态音频创作模型，支持视频参考、6分钟超长直出、多音轨自由拆分、30+语言翻配

Seed TTS 3.0

新一代语音合成模型，主打声音表现力和精细化控制，支持80+控制标签，定价仅为ElevenLabs V4的四分之一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef7afbde&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4KW1YfFgWQmcubDD7KyIPdtmFI1517icQXTTbfulenoUZibKqOHhgUQ2obOJhZ9Tyb3OKVmI3t2qOAnemFNpuhng6lGTNOZaNe5MeNnKnfiaqM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一个解决完整作品的声音创作问题，一个解决人声表达的精细控制问题。

这一次，字节想解决的，是AI内容生产中长期被低估的一块拼图。

## 01

## AI终于开始看着画面，创作声音了

我一直觉得，声音是影视创作里一项非常容易被低估的能力。

同样一个人在深夜的街道上行走，配上轻快的爵士乐，就是一部都市爱情电影；配上低频震动、急促呼吸和若隐若现的脚步声，立刻变成了一部悬疑片。

画面完全没有变化，但故事变了。

过去做AI视频，声音基本有两种解决方案。

一种是让视频模型直接生成音画同步的视频，效率很高，但声音细节、情绪层次和后期可编辑性存在局限。

另一种是先生成视频，再分别制作人物对白、环境音、拟音和背景音乐，最后交给剪辑软件进行混音。

后者效果上限更高，但工作流非常繁琐。

Seed Audio 1.5这次最值得关注的升级，就是**视频参考能力**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd3f7cac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4KW1YfFgWQmw24GApCzsbpX7ia3S5aEoWCA3LYBSR2Yib3Eibs5urtC0IJ4k3CiaLWeFxib8Qr6JU13FbPud7Fokw1O7ALRu4KAjqHdyjR0NzwJI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它可以直接理解视频画面，结合文字提示词和多段音频参考，统一生成人物对白、环境声、音效和背景音乐。

创作者可以给它一段无声视频，再告诉它，希望这个世界听起来是什么样的。

我设计了一个很适合检验这项能力的案例。

**案例一：《最后的巨兽》科幻电影****预告片**

公元2036年，一个怪物入侵了人类都市。

输入Seed Audio 1.5的Prompt：

根据参考视频生成具有电影质感的完整声音设计。开头营造废弃城市的空旷感，包含风吹过建筑、金属零件碰撞、机械脚步与轻微伺服电机声。机器人进入博物馆后，环境声逐渐收敛，突出空间混响和电子设备启动的声音。录音设备开启时，出现带有年代感的人类女性旁白：“如果还有谁能听见这段声音，请记住，我们曾经来过。”随着全息城市亮起，弦乐与电子氛围音乐逐渐展开，结尾保留一段短暂的寂静。整体克制、深邃，具有科幻电影的叙事感。这个案例，仔细听，会觉得非常有巨兽来临的压迫感。

还有值得关注的，不单单是某一种声音有多逼真。

而是模型能否理解，什么时候应该让声音出现，什么时候应该让声音消失，什么时候音乐渲染氛围，什么时候一个很轻的环境音就足以推动观众的情绪。

专业声音设计的难点，从来不只是造出一种声音，而是组织声音之间的关系。

```
提示词：

```
安静的室内环境，无背景音乐。  
人声处于绝对前景，极近距离拾音，呈现强烈的 ASMR 立体声空间感。   
青年女性，声线轻柔气声，甜美温和，极近距离收音，中文，ASMR视频）极近距离对着麦克风，用轻柔甜美的语气说道："你怎么还没睡呀"   
主播说话的同时，女孩的手连续抚摸毛茸茸的麦克风防风罩，发出沙沙的摩擦声。   
保持低语，用气声语气平稳地介绍道："今天真的是漫长的一天呢。"   
主播说话的同时，女孩用指尖有节奏地敲击麦克风防风罩，发出短促的得得声。  
语气略带调皮，语调微微上扬地补充："你们都不睡觉，那我也不睡觉，把你们都哄睡才好"句尾抚摸柔软物品的沙沙声带有截断感。

Seed Audio 1.5还支持同时输入最多6段参考音频。

创作者可以提供自己喜欢的环境声、旁白音色或者音乐氛围，让模型在理解视频内容的基础上进行综合创作。
```
```

做出来的广告片、MV，也都有很不俗的视听体验。

相比视频模型直接生成的声音，这种独立的专业音频创作方式，拥有更大的表达空间，也给后期制作留下了更多自由度。

**以前，我们是在给画面补声音。现在，AI开始理解声音在画面里承担的叙事任务。**

## 02

## 一次生成6分钟，AI音频开始进入专业生产

如果说视频参考解决的是音画之间的协作问题，那么Seed Audio 1.5另外三项升级，解决的就是音频能不能真正进入规模化生产的问题。

首先是6分钟超长音频直出。

上一代模型单次生成时长约为2分钟，这次直接提升到了6分钟。同时，时间戳控制进一步覆盖对白、配乐、音效和环境声。

这个能力特别适合有声书、播客、纪录片解说等长内容场景。

**案例二：把武侠小说说变成沉浸式广播剧。**

想象一下，一个混合了科幻元素的武侠小说。

传统有声书可能只需要一个人朗读，但我更希望听众能够闭上眼睛，直接进入故事发生的世界。

Prompt：

将输入的武侠小说文本制成沉浸式有声书。保持人物音色、叙事节奏及整体声音风格的一致性，避免音效遮盖对白。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16e1ef73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4KW1YfFgWQngLZChu7O1VjZicb5wZsec6XickHN7tUE8gkmRDwfnz6U76SwgFwSic8UOE0AWahpTexBuLGyYs42f8QDjAZTTl9ibIZjS51eiaiauk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

现在的Seed Audio 1.5，可以直接生成6分钟的内容。

对于一段广告而言，已经是远远超过常规需求的长度；对于有声书而言，它能够覆盖一段相对完整的故事情节；对于纪录片而言，它也足以支撑一个独立的叙事章节。

这是我的武侠小说，风声、雨声，老人的对白，非常有味道。

创作者可以减少长音频生产过程中频繁切片、拼接和修补的工作，把更多精力放在剧本和内容本身。

第二个能力，是**多音轨自由拆分**。

专业创作者都知道，生成一段好听的音频是一回事，拿到一段可以继续编辑的音频又是另一回事。

客户觉得背景音乐太响了怎么办？某一句对白需要重录怎么办？环境音需要保留，但配乐需要换掉怎么办？

如果所有声音都混在一条音轨里，这些需求都会变得非常麻烦。

Seed Audio 1.5支持将人声、音乐、音效等音频要素独立拆分，创作者可以继续在专业编辑软件中调整各个轨道。

这意味着AI交付的不仅是一份最终成品，还可以是一份具备二次创作空间的生产素材。

第三个能力，是30+语言的视频翻配。

我在做AI创业和出海业务的过程中，对这个需求感受非常深。

很多中国创业团队能够做出不错的产品，但一条产品宣传片到了日本、美国或者欧洲，就需要重新翻译、配音、调整节奏，再交给本地团队审核。

视频内容本身没有改变，却需要重复生产很多遍。

结合视频参考、长音频生成、多音轨拆分和多语言翻配，Seed Audio 1.5实际上把过去分散在多个软件、多个岗位里的工作，收敛到了同一个模型中。

这也是我判断一个AI模型是否具有商业价值的重要标准。

它究竟只是增加了一种生成能力，还是缩短了一条真实存在的生产链路？

## 03

## Seed TTS 3.0，让AI声音真正拥有演技

如果说Seed Audio 1.5更像一个AI声音导演，那么Seed TTS 3.0更像一个可以被精细调教的AI配音演员。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cb8cb032&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4KW1YfFgWQmVVcvNKXqwxuJM0X35OzcUiacjVWMKCFSmHnWJHLOwjo2c6icCWicC7VlicZjHG7W71174SDFqwRR8qZzqMLGDGZMCV6un06vequc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

过去几年，TTS技术已经解决了很多基础问题。

发音越来越准确，声音越来越自然，机械感越来越弱，甚至可以复刻一个人的声音。

但能说人话，和会说人话，中间还隔着很长一段距离。

Seed TTS 3.0围绕表现力重新设计了语音生成能力，支持**80+种行内表达标签**，创作者能够在具体语句中控制情绪、副语言和表达细节。

它还拥有1000+发音人声库，其中包含500+精品音色，支持100+种语言和17种中文方言。

**案例：给自己打造沉静轻松音乐。**

我给自己设计了一个每日睡前轻松音乐，有专门设计的歌词，也有曲调。

**案例：一个妥帖的AI客服。**

客服的声音，好的音色就会让人印象加分，合适的语气语调更是能解决问题。

Seed TTS 3.0的行内标签控制和韵律美化能力，可以让开发者根据不同的对话场景，设计更符合语境的语音表达。

对于AI语音产品来说，声音本身就是用户界面。

除此之外，Seed TTS 3.0还提供了两种声音复刻方案：

IVC极速复刻，适合需要快速创建专属声音的场景；PVC专业复刻，则面向对音色还原和声音品质要求更高的专业生产需求。

结合韵律美化能力，声音复刻的价值也不再局限于音色相似，而是进一步走向自然、有感染力的表达。

[embarrassed]Wow, what makes me unique? That’s… a really big question. I don't think I've ever tried to articulate it before. Give me just a second. [swallows] Okay. [muttering] I guess it has to be what I went through as a teenager. After the fire, I mean. [trembling]For so many years, I let that one event define everything about me. [confident]But rebuilding from that taught me a level of resilience I never knew was possible. It’s that journey from brokenness to strength that truly sets me apart. It’s my entire story.

衡量新一代TTS模型，也需要超越传统的发音准确率指标，把自然度、情绪表现、音色一致性以及指令遵循能力纳入评价体系。

更有意思的是，按照此次发布的定价口径，Seed TTS 3.0的价格仅为ElevenLabs V4的四分之一。

对于每天需要生成大量语音的游戏公司、有声书平台、AI教育产品和智能客服系统来说，这种成本差距足以影响产品的商业模式。

过去因为成本太高而无法实现的语音交互体验，现在有机会成为产品的标配。

## 04

## 字节的多模态模型，正在从生成内容走向生产内容

看到藏师傅最近也在玩**Seed Audio 1.5，我觉得说得很有道理。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=265aa2e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQmvFayllbL1yecDibznicEqgx7d47YzQ81YybsvV0gqtm6ztdiclP4iaVJpPIdFFVhuvE494e4lTIBicAibtomGrHm526W1xtOFN6sT8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

长提示词、复杂编排、一流效果……这是字节在多模态领域拉起来的又一个新长板。

从Seedream的图像生成，到Seedance的视频生成，再到如今的专业音频创作和高表现力语音合成，字节在各个模态上的能力都在肉眼可见地提升。

尤其是Seed Audio 1.5，可以说是Seedance的天然拍档。

一个负责构建视觉世界，一个负责赋予世界声音，再通过Seed TTS 3.0实现更精细的人声表达。

**我在想，未来多模态模型的竞争，比拼的不仅是单个模型的能力上限，更是不同模态之间的协同效率。**

对于创作者而言，完整视频音频创作用Seed Audio 1.5，高可控语音生成用Seed TTS 3.0。

也许，当图像、视频、声音的创作壁垒被逐一打破，真正限制内容生产的，将不再是技术和成本，而是人的想象力……

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75fcc934&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4KW1YfFgWQkdDE8hWcMU21SfShJxpwicjIpJyJcsaE9DVFMLGbKq9X93HoMjTrxzzibVjQe3rDNfkaGU1Imft1jf6Sr9NWKQfdDaUek36Mbn8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6db73a34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQliaFTsXf2QXNj2qQrHMhRuM62s91TiaCjIHJemNqNSJ9XcHLJ1FwyuKC2b7MzF5xHEE6WHp1um78iaF6ISViacv1g7uefiaylecR9k%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

**朋友圈会发一些具体的案例和商业化日常～**

**AI交流，欢迎加我本人微信：FrankGPTs**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5700d2c1&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2Njg0OTEyNQ%3D%3D%26mid%3D2247498658%26idx%3D1%26sn%3D699e6ada36b9cdd39da8fcc26f41a2eb)
