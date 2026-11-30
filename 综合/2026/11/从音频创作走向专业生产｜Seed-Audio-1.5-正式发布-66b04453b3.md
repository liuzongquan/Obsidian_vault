---
title: "从音频创作走向专业生产｜Seed Audio 1.5 正式发布"
source: "字节跳动Seed"
category: "综合"
score: 86
published: "2026-11-30T20:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494880&idx=1&sn=122dbb1505df4bcdbdfc6aae371c3982"
tags: ["Seed Audio 1.5", "音频分轨", "全模态参考"]
---

# 从音频创作走向专业生产｜Seed Audio 1.5 正式发布

字节跳动Seed发布Seed Audio 1.5，支持文本音频视频全模态参考与分轨输出，单次生成最长6分钟。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494880&idx=1&sn=122dbb1505df4bcdbdfc6aae371c3982)

## 内容

原创 字节跳动Seed 2026-11-30 20:33 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=112e8aca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FpPBYFCwmHEnZ44xHdcHN2tynNRWq5u6DcWB1libJsdicrLyEmiaYyVgdzCFyKoCrhm8dtic4pVyw0BHmJ1aa3SvlNCJwGicfYyYjGOqLicns8u770%2F0%3Fwx_fmt%3Djpeg)

突破全模态参考、音频分轨能力，单次最长生成6分钟

Seed Audio 1.0 发布后，我们持续关注用户在真实创作中的使用需求。随着模型进一步用于影视、广告、有声书和播客等专业生产场景，我们观察到，用户的需求不止于“生成一段完整音频”，而是进一步要求音频服务于画面和叙事，并能根据内容变化和制作要求持续调整。这要求模型理解更复杂的创作意图，并输出更精细、更可控的结果。

为此，**我们正式发布新一代音频创作模型 Seed Audio 1.5。**面向专业生产场景，Seed Audio 1.5 重点突破全模态参考和音频分轨能力，并进一步延长单次生成时长、提升声音编排的准确性，支持用户更自由地组织声音、实现创意，进一步释放专业生产力。

本次升级主要体现在三个方面：

* **全模态****参考创作音频：**Seed Audio 1.5 新增视频模态参考能力，模型可根据视频画面生成与之匹配的完整音频。目前，Seed Audio 1.5 已具备文本、音频及视频全模态参考能力，并支持不同模态灵活组合。模型还能针对视频中的语音进行跨语种翻配，已支持 30 多个语种的视频翻配。
* **音频要素分轨输出：**Seed Audio 1.5 支持独立输出人声、音效、环境声等轨道，并可进一步按角色或声音类别拆分。模型能够根据用户需求灵活确定分离目标，同时减少非目标声音的残留与串扰，提升生成结果在专业后期制作中的可用性。
* **单次最长生成 6 分钟，声音编排更精准：**Seed Audio 1.5 将单次生成时长由约 2 分钟提升至 6 分钟，并将时间戳控制从对白扩展到音乐、音效和环境声等全部音频要素，在更长上下文中实现更细粒度的声音控制。

目前，Seed Audio 1.5 已上线即梦、剪映等平台，API 将于本周上线火山引擎，欢迎大家体验。

> **项目主页：**
>
> **<https://seed.bytedance.com/seedaudio1_5>**
>
> **体验入口：**
>
> **1）****即梦****网页版-创作-生成-音频生成-Seed Audio 1.5**
>
> **2）剪映PC专业版-轨道音频模块/剪映Hub音频生成-Seed Audio 1.5**

### 全模态参考

### 画面、文本与音色共同约束音频生成

在真实的视频内容创作中，声音不会脱离画面单独成立，而是需要配合画面中的场景、人物、节奏与情绪，共同完成内容表达。比如，同样是“人推门进入房间”的场景，在不同视频中，推门速度、人物状态、镜头节奏和情绪可能完全不同，对应的对白、音效、环境声和音乐也要相应调整。**过去，仅靠文本逐项描述需求较为复杂，且画面一旦改变，需求就要重新调整，输入成本高，也难以稳定生成与画面准确匹配的音频。**

为此，**Seed Audio 1.5 新增视频****模态****参考能力，模型可直接以视频画面为依据，生成与之匹配的对白、音效与音乐。**此外，模型支持用户单次输入 6 个音频作为参考素材；针对文本参考，模型增加了提示词优化 Skill，用户只需提供原始文字，Skill 会在保留台词与明确要求的前提下，补充可执行的表演、音乐、环境声、音效和时间组织等描述。

**目前，****Seed****Audio 1.5 已具备****全模态****参考能力，并且通过统一的多模态建模，模型能在文本、参考音频和参考视频的任意组合下生成符合预期的完整音频。**具体来说，模型根据参考视频的画面定位发声事件：口部运动对应对白区间，物体接触对应瞬态音效，场景切换触发环境声和潜在的音乐转变；文本补充画面无法确定的信息，如旁白、画外音等；参考音频则被编码为声学条件，控制 “谁说哪句话、使用哪种声音” 。

文本、音频和视频代表三种不同模态的信息，要让这些条件共同发挥作用，不能只是简单的叠加输入，**Seed****Audio 1.5 将视频表征与文本、音频表征融合到统一条件空间中，并在同一时间轴上完成跨模态对齐**，使模型既能理解全局，也能定位局部事件，并学习画面变化与声音变化之间的对应关系，最终帮助用户高效、准确地生成预期音频结果。

在这一段「轨道站破舱救援」的视频中，男女主角经历了从舱内走向舱门的场景变化，伴随拖拽工具箱、抢修破舱、操作封堵板的人物动作，并全程处于暴风雪的环境中。模型理解了故事发展的顺序、镜头切换和画面节奏，判断对白何时出现、音效落在哪个动作、环境声如何变化、音乐何时进入或退出，最终生成与视频内容准确匹配的完整音频。

此外，**Seed****Audio 1.5 还能针对视频中的语音进行跨语种翻配，**模型能够先理解视频中目标语言的整体表达，再根据原视频的说话区间调整翻配的句长和停顿，同时尽量还原说话人的音色、情绪、呼吸和笑声等副语言特征。最终在沿用原视频时间线的基础上，输出不同语种的翻配音频。目前，Seed Audio 1.5 已支持 30 多个语种的视频翻配。

### 音频要素分轨输出

### 提升专业后期可用性

在影视、广告等专业生产场景中，拍摄完成后通常需要经过画面剪辑、调色、视效以及声音编辑与混音等多个后期环节。其中，声音后期需要分别处理对白、音乐、音效和环境声，精确调整各自的清晰度、响度、节奏与空间关系。若这些声音在一条混合音轨中，制作人员便无法针对单一要素进行精细调整。

**Seed Audio 1.5 支持音频要素拆分输出，能独立输出人声、音效和环境声等轨道，并按角色或声音类别进一步拆分。**

**同时，与业内常见的预设分轨不同，Seed Audio 1.5 还支持更灵活的拆分方式。**常用的分轨方法通常只能提取预先设定的单一声音类别，例如全部人声或全部音乐。**Seed Audio 1.5 可以根据用户指令，提取单个角色的语音或某个具体音效，也可以同时提取 “人声+音效”、“音效+音乐” 等声音组合。**如果用户需要针对人声和音效同时进行后期制作，模型可以直接输出相应的组合，省去逐轨分离、处理和重新合并的步骤。

这得益于模型对用户指令的遵循能力，Seed Audio 1.5 将输入音频和文本指令融合为统一的联合表征，让文本指令直接参与音频内容的识别和拆分，使模型能够按照用户的要求定位并提取相应的声音及其组合。

除了拆分方式更灵活，分轨结果的清晰度也是后续制作的关键。基于升级后的音频表征，模型让拆分后的音频在单条轨道尽量只保留目标声音，减少不同要素之间的残留与串扰。同时，多条轨道在重新组合时，又能让角色音色、事件位置、响度关系和空间感上彼此对齐，并与完整混音保持一致，进一步提升生成结果在专业生产中的可用性。

### 单次最长生成6分钟

### 全音频要素精准编排

为满足用户更复杂的创作需求，模型整体提升了可承载的任务规模：**Seed Audio 1.5 单次最长支持 6 分钟音频生成，并支持通过****时间戳****控制语音、音乐、音效和环境声等全部音频要素。**这也要求模型在更长序列和更多条件下，持续理解并生成完整声音场景。

生成时长的增加对声音的一致性和叙事连贯性提出了更高要求，音频越长，模型需要持续处理的跨时间约束就越多：角色的音色要跨段稳定，语速和情绪的变化要有连贯性，环境声不能无故跳变，音乐还要形成段落、并随着情节发展和收束。**Seed Audio 1.5 基于压缩后的声学表征进行长****序列建模****，将单次输出能力从约 2 分钟扩展至最长 6 分钟。更**长的统一生成窗口让模型可以在同一上下文中安排人物、叙事和音乐，避免了用户把多段短音频拼接成长音频导致的边界不连续等问题。

比如在有声书的场景中，名著通常篇幅长、人物多、关系复杂，如果生成有声书，这对角色区分、情绪变化和叙事连贯提出了更高要求。Seed Audio 1.5 可以在长时生成的基础上，理解同一上下文中的人物关系和叙事进程，保持角色音色、情绪和故事节奏的连贯，带来更完整、更沉浸的有声书体验。

随着内容变长、角色和音频要素增多，声音何时出现、持续多久、如何衔接，也会直接影响整段内容的完成度。Seed Audio 1.0 已经支持通过时间戳控制对白，**Seed Audio 1.5 进一步将这项能力扩展到音乐、音效和环境声等全部音频要素，**模型能在同一条时间轴上安排不同角色的发言轮次、碰撞等瞬态音效、持续变化的环境声以及音乐段落的起止位置，使不同音频要素在指定区间内自然进入、衔接或收束。相比先生成、再后期手动移动素材的方式，这种做法将时间约束前移到生成阶段，减少了后期对齐带来的语义断裂和声学不连续。

## 评测结果

为了更全面地验证 Seed Audio 1.5 在真实专业生产中的表现，我们围绕全模态参考、视频翻配、音频分轨输出以及时间戳控制能力进行了主观评测。

Seed Audio 1.5 在文本、音频和视频等不同模态参考条件下均保持稳定表现。其中，针对新增的视频模态参考能力，模型在 TV2A 与 TAV2A 任务上均保持高可用率。在文本、音频模态参考方面，在 T2A 与 TA2A 的任务中，Seed Audio 1.5 的中文、英文和多语种音频输出效果，相较于 Seed Audio 1.0 均取得明显提升。展现出模型在面对更复杂的输入条件和跨语言场景时，仍能输出高质量的音频结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=25ae59e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FpPBYFCwmHElhBb4gHXpgEmVjGvck8A8IEmFkZ1lPmMc8Uc6Ka0kvfEMggiaALmZomFaXGR8qXcpTKWz5G5vKkuibYkz24UcuSu5xEafTw6aRs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*（a）**Seed**Audio 1.5 在 TV2A 与 TAV2A 任务中的可用率*

*（b）Seed Audio 1.5 与 Seed Audio 1.0 在 T2A 与**T**A**2A**任务中表现对比*

围绕多语种音频生成，我们还进一步针对具体的高优语种展开评测。结果显示，相比 Seed Audio 1.0，Seed Audio 1.5 在 13 个高优语种上均有提升，在指令遵循与人声自然度上表现出稳定的增长趋势，体现了模型在多语种生成上的稳定性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49c1c690&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FpPBYFCwmHEmq2RhdzZU1GKxZO6SaC0Zw6PHJ9boQYr2IX7NdaKNFRDp68g7BG15HMw1wnYr0fevIjzmbctzY3ObNRuialusFDbxo35m9uDRQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Seed Audio 1.5 与 Seed Audio 1.0 在多语种生成任务上表现对比*

在视频翻配任务上，我们评测了中/英文翻配多语种的表现。结果显示，Seed Audio 1.5 在翻译质量、音频质量、音画同步方面均表现出明显优势，体现了模型跨语言泛化能力。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b43aebc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FpPBYFCwmHElXlzhctHEB6lY11mB8Wtm5pcccQic8yrib9fuhQxI7f6ibr7XvTiczsXOe4Ok6nwfLv8bXt5HcybyjZhxUibWVTuVY3goohlNOodD4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Seed Audio 1.5 在视频翻配任务上与其他模型主观评测结果*

在音频分轨能力上，Seed Audio 1.5 在纯人声分轨中可用率超过 96%。面对人声、音乐和音效共存的复杂音频，Seed Audio 1.5 能更好地拆分不同声音要素，可用率和优良率均明显高于其他模型，体现出较高的专业生产可用性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61d3ba72&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FpPBYFCwmHEmLObibOCR9p6qKyQicgiciboKozmr9ibJSD3Lb1E6avS8HJGp3QCExV8K3msoia7mKibXElbaW7wQgvhLrA0q6dicgjibbdNfia8cf7PPWw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Seed Audio 1.5 在音频分轨任务上与其他模型主观评测结果*

在时间戳控制方面，Seed Audio 1.5 在 T2A、TA2A、TV2A 和 TAV2A 任务中均表现稳定，各任务可用率均超过 85%，优良率均超过 73%，展现出模型对全音频要素的精准编排能力。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=00929930&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FpPBYFCwmHEl5bz8VW9JqH3VVUKL5U3kiaMOAqMOqYXOicxoJ82mqya39u3ZWwI2f8hh7oVcmpDKbqWApdrEaiapPNXIsJAQZ4Hicau2tiaf2m0oU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Seed**Audio 1.5**时间戳**控制能力在不同任务中的主观评测结果*

## 写在最后

如果说 Seed Audio 1.0 让模型开始具备生成完整声音场景的能力，Seed Audio 1.5 的生成结果则进一步贴近真实生产环节需要的交付内容。在此基础上，我们也在探索更多音频创作 Agent 能力，让用户更轻松地将脑海中的声音变成可以听见的作品。

在视频配音的场景中，我们后续将上线视频配音 Agent。用户只需上传视频，简单说明配音要求，即可生成角色声音自然、语气与情绪符合人设、音效与环境声贴合画面、配乐连贯的完整音频，进一步降低视频配音门槛。

在有声剧领域，我们正在打造一套端到端方案：用户输入小说原文，无需额外处理，它能自动完成原文解析，电影化编排剧本并设计角色音色，融合角色表演生成音频片段，自动质检与衔接处理后交付，最终生成章节或全书级的有声剧。

此外，我们也将持续优化模型能力。我们发现，模型在长时复杂音频生成中仍可能出现少量指令遵循遗漏；低资源语种及口音也需要更多高质量数据来进一步改善韵律自然度和文化语境表达；分轨结果仍可能存在少量声音泄漏，复杂时间戳的精确遵循能力也需持续优化。

未来，我们将继续提升跨模态对齐的稳定性、长音频生成质量和分轨输出能力，并探索更多的编辑能力，让声音创作进一步释放专业生产价值。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e75ff803&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FpPBYFCwmHEm0p9kiaRh6ZULYmyhYeO54Y4LdAicjF4oWjlibhUeKbk0GCMd9UpibuicG1Vu0NX0o3mpxmUhAm8FzhF786NDCKFqxAKnKHkoAowibY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3afa604&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FpPBYFCwmHEnHKFOTeZvriaKkNOxw8lRHnQLfz2yRXYYJJ1wHibawW7qGzvR2kSxElx41CXxs5v3sZ9SQAiaw8fQnLmib13znSPibnZr4hY3Z0U8A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6ddb42b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FpPBYFCwmHEk9enVibnnR9DlVTbsibk4ExTe6FYVARcbbvtYYtf2xBOS6XypPw1FGzPyEwxu0ibg5AI6ZLknCka69GZeU7akm9ciavSm8tUXfDPU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494117&idx=1&sn=479ffb4e9fc90fa66d5bf531a84376a7&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f445404&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FpPBYFCwmHEk2bPf4jG6o9E9warvw07JNUv8S6af0bHOYuDlRNh4UF20oUQPFJAjxCHvYAtJlI6UBT21HMvSz6peDT9Z0OTIDwD7YHiaCmaqo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[阅读原文](https://research.doubao.com/zh/seedaudio1_5)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=60591066&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY5MzYxNg%3D%3D%26mid%3D2247494880%26idx%3D1%26sn%3D122dbb1505df4bcdbdfc6aae371c3982)
