---
title: "公开1个能给你任何常用Agent装上AI视频工作流的新技巧"
source: "卡尔的AI沃茨"
category: "人工智能"
score: 70
published: "2026-11-30T17:06:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247514207&idx=1&sn=b25451aa4ec82f1d842480156d1c7b96"
tags: ["Seedance MA", "视频工作流", "提示词扩写"]
---

# 公开1个能给你任何常用Agent装上AI视频工作流的新技巧

介绍把Seedance Managed Agents接入常用Agent做视频工作流，支持上下文记忆、分镜扩写与自动验收。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247514207&idx=1&sn=b25451aa4ec82f1d842480156d1c7b96)

## 内容

原创 AI沃茨 2026-11-30 17:06 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=43f4cc02&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FVNz1x8bH8FwsI9srlS7MdC7kzFzPfhf6oXQ551BjXCRkJibUP5Bl7MGdianbmevum1uCxiakia9sMms3ibVJo72rb5nETpB9beIFYQrHiaV5r4xz8%2F0%3Fwx_fmt%3Djpeg)

对话即所得

我发现一个痛点，

不少Agent都自带视频生成能力，Muse能生，Grok Bot也能生。

但真的很少有人提这件事，或者说要整一个工作流出来。我用了一阵子之后理解了原因。在这俩 Agent里生视频，感觉就像临时接了一个接口。你说一句话，它给你一段片子，然后就没了。

想传一张参考图让它照着来？想看看上一轮生成了什么接着改？你想把之前传过的素材挂到新任务上？

统统没有。

我在视频 Agent 里用惯了这些东西，到了 Muse 和 Grok Bot 的对话里，全断了。

不过最近我还是找到了新的解决方案，Seedance Managed Agents。

刚听到这个名字的时候我也没太多期待，但接进去跑了一圈之后，这玩意儿跟muse、grok这些Agent上那些视频生成体验完全不一样。它是一个带上下文的创作Agent，同时我可以放到任何一个我常用的Agent里面，包装成视频工作流。在同一个对话里传过的素材、改过的稿、跑过的任务，它全记着。

那我先用同一条提示语在三个Agent里各跑了一遍短片做基线对比。

提示语是这样的，

提示语

**夏日傍晚的中国南方渔港，穿米白衬衫的女性从旧木门走出来，走几步转头看海，大约 10 秒，16:9，720P，一镜到底，只留环境声。**

这段话分别发给了 Muse 原生视频、Grok Bot 和接了 Seedance MA 的 OpenAI Dots。三家都交付了约 10 秒的横版原片，差别其实还挺明显的。

MA生成的那条，画质最好。人物、服装、环境的连贯性，光线的自然过渡，都比另外两条好一档。

让我在意的是，MA 在生成之前会先把我的提示语扩写成一份很seedance 2.5的分镜方案，按秒数安排动作，然后才提交生成。生成完了它还会自己验收。

拿刚才渔港这条来说，MA 实际提交的分镜分了三段。0–3 秒从木门走出来，镜头从侧前方跟拍。3–7 秒沿步道往前走，镜头绕到侧后方。7–10 秒放慢脚步，转头望海。生成完成后，它又查看了画面，核对了文件规格。

![这是AI视频生成平台的任务运行调试界面，界面左侧的时序运行记录以蓝底Thinking块、紫底Agent块、浅绿底Bash块依次展示全流程节点，完整记录了从任务接收、Agent生成、任务拉取，到文件核查、问题排查、最终执行命令的全部操作轨迹。界面右侧高亮标注的「已运行1」状态清晰显示后台当前任务运行进度，还展示了video_generate工具的具体参数，包含10秒时长设置、输出路径以及对应的视频生成提示词，直观呈现出该视频生成任务全链路的可追溯特性，佐证了这套系统可精准定位创作全流程各环节问题的能力。](https://wechat2rss.bestblogs.dev/img-proxy/?k=572fc687&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FVNz1x8bH8FyhVEHJ6ruJVmYKJtXnyrYxu8SoJVY6v7Xm4P8p7ia8VLQiaFcduh9ISs4mEu7L8AUwCBibIEvmh7Fkzqn6S95IN1iaq2rdsbUYt8Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

哪一步出了问题，我能精确定位到是提示词扩写的锅还是视频模型的锅还是验收环节的锅。Muse 和 Grok Bot 生完就生完了，中间发生了什么我根本不知道。

OK，所以接下来我想用一个完整的创作项目试试MA到底能不能撑起场子。

英伟达在 11 月 23 日宣布老黄回归。我想借这件事做一次虚构的视觉企划，一张海报、一条 TVC、一个悬疑短剧。我是在 DeepSeek Harness 里做的。

![这是一张创意概念海报，海报上半部分为米白色，下半部分为深祖母绿色，两部分的交界位置带有印刷网点质感。画面主体是四个超大的深绿色宋体字“黄者回归”，一块带有三枚散热风扇的定制显卡从画面右下往左上穿入字体，局部遮挡了部分笔画但标题依然清晰可读。显卡侧边融入了黑色皮衣的缝线与皮面纹理，海报右上角配有“黑皮嵌面”的局部细节示意小图，左上角配有文字“把黑皮衣，穿到显卡上。”，底部标注有“概念设计·非官方发布”，完整呈现了将标志性黑皮衣特征融入显卡设计的创意。](https://wechat2rss.bestblogs.dev/img-proxy/?k=e9daefc6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FVNz1x8bH8FxgS8aEpDFE8NyntqqPzq1SIaicALIR3CzshquKicJc95bUwOoibIosGg1HemWibAYY8xf4KTDTqib5cjAZ0gfnfDQDYwoUuCVxVnNQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

第一步，先做一张海报。

创意是把老黄那件标志性的黑皮衣变成一张显卡的设计特征，三枚风扇、黑皮嵌面、缝线和一道祖母绿斜线。

海报的视觉风格参考了一张花卉印刷品，只取它的版式、网点和颗粒质感。

这张参考图之前就传进了方舟，有现成的引用编号。我在 DeepSeek Harness 的原对话里续了一轮，告诉它用这张参考图、只出一张。

提示语里我写得很具体，

提示语

**上米白，下深祖母绿，交界有印刷网点，超大宋体横贯画面，三风扇皮衣显卡从右下往左上穿进字里，遮掉一些笔画但标题仍然可读。**

然后同一张显卡母图，我拿来做了一套八张详情页海报。

![这是同一显卡母图衍生出的八张详情页海报中的八连展示图，所有海报均以搭载三风扇的黑色显卡为核心展示主体，统一采用暗调底色搭配绿色点缀的视觉风格。左上角首张海报呈现了身着皮衣的男士手持显卡的画面，配文“勇者回归”；其余七张海报分别从显卡整体外观、皮纹质感细节、风扇风口特写、装机效果、设计亮点展示、开箱场景、整套产品陈列等不同维度展开，对应不同的镜头侧重与使用场景，完成整套详情页海报的视觉呈现。](https://wechat2rss.bestblogs.dev/img-proxy/?k=45816844&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FVNz1x8bH8Fy2IGo86dbStSF9kTWclfGJz0qhCibaEbsEbh1SaGNQp1Pz39UdqbdI55WZ6ABbFYfAmQkHogq58C7QLYsLZ7j2CqLYSUuQw7vg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

人物封面和显卡母图先用 ImageGen 定下来。剩下七张底图交给 Seedance MA，全部挂载同一个母图编号。从皮纹微距到装机场景，每张只改镜头和用途。最后我统一加上中文文案，凑成一套八张。

顺着海报再聊聊 TVC。

海报定了产品外观之后，我想用同一张显卡做一条 20 秒的宣传片。

创意一句话就能说清楚，**穿皮衣的男人回来了，这次他把皮衣穿到了显卡身上。**人物全程只给背影、手部和皮衣袖口，不露脸，观众看皮衣和走路姿态就懂是谁。产品用虚构品牌 HIDE。

我写了六个分镜，空舞台顶光开场，灰白短发黑皮衣背影走过服务器走廊，微距下皮革自己流过来包住裸卡，鞍线一针针收紧，然后转台旋转产品英雄镜头，皮手套把显卡插进主板咔哒一声灯全亮，最后纯黑背景定格热气升腾。

但是，6 到 10 秒那段不对。我写的是皮革自己流过来包住显卡，模型给我生成了一双手在系皮绳，显卡轮廓也看不清。

我这时候就可以用MA单独重跑了后 4 秒。提示语里加了一句 no hands no people in frame，然后把结尾写得更具体，要求定格在皮质显卡的四分之三顶角。

这次皮革真的像液体一样流过去了，鞍线自动缝合，定格画面清晰。

第三个案例就更有意思了。

![这是一段AI创意生成相关内容的配图，画面设定在装饰着复古吊灯、立着高大格窗的庄重欧式会议室中。画面中心是双眼泛着亮绿色荧光的老者木偶，他双手提拉细线，操控坐在长桌两侧的另外两名西装革履的木偶人，桌面中央的方盒裂开缝隙，透出明亮的绿色光线。三名端坐桌前的木偶手边都摆放着纸笔与卷轴，背景里还隐约可见其余木偶身影，整体画面契合了通过SMA工具精准操控生成效果的创作语境。](https://wechat2rss.bestblogs.dev/img-proxy/?k=a83f9adc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FVNz1x8bH8FwlTuSECCC1odCibCagoZoaKYhEuAicGbracdFslFIaXThZRBGiau1icYuvTbMFFYnj2pH2qgK5O4NsU0yibGbjT92I88hcIc3dnLME%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

我们完全可以让常用Agent搓出来一个超长的提示语，然后直接做出来一个悬疑短剧。同样围绕离任复任这件事。

故事只有三个人，左边董事，右边董事，老黄。场景是一间木偶质感的董事会会议室，桌上放着一张离职文件和一张候选卡。

我不剧透太多，你就想象一下这个画面。

左边董事语气笃定地说，老黄已经离职了，这次只从外面选人。

右边董事看了看文件，停半拍，可他都离职了，不就算外人了吗？顺手把候选卡推回去。

然后时间盒亮起绿光，镜头顺着两根细线往上走，看到线都握在老黄手里。

细思恐极啊，细思恐极

我把完整剧本和时间码一次发进去，沿用原来的分镜图定住木偶造型。上面这条是单次生成的 30.05 秒原片，中文对白也在同一轮里出来了。成片里他问完「你们支持我回英伟达吗」，两位董事齐说「当然」，然后切到老黄的脸。脚本里写了走上台，成片直接用了特写收尾。

![这是一份复盘Seedance两个人案例的实测记录页面，清晰罗列了该案例的各项运行实测参数，涵盖请求标识、批次状态、音视频编码格式、模型版本、实际耗时、画面与音频参数、文件大小等详细信息。页面下半部分标注“声音：台词确实说出来了”，说明经whisper转写校验成功获取到对应台词内容，还补充记录了实测得到的完整台词文本，该页面用于核对本次案例的运行效果，佐证成片使用特写收尾、台词内容完整呈现的实际情况。](https://wechat2rss.bestblogs.dev/img-proxy/?k=8be25e97&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FVNz1x8bH8FwawkpaAMZTmZxuYicWuLyq42icrhONJJa8d25Hss1VAh0NbfrgZS9lLfVO1BgS06jPPwrialXqS4klgVwxicap5028mXGa0WJ3h5s%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

如果你也想试试改造一下你的Agent，这是我跑通的路径。

![这是Seedacne × Dots的功能说明页面，顶部设有中文、English、日本语的语言切换选项，核心主题为“在Dots重说一句需求，让你自己的视觉创作Agent交真实的图片和视频”。页面标注有CHECK、PASSING等状态标识，说明该方案可将用户的火山方舟Seedance Managed Agents接入OpenAI Dots，支持复用现有Agent完成私有接入校验。页面还展示了示例饮品实拍图、操作说明弹窗与最终生成的对应素材效果，直观呈现该方案产出真实图片、视频的落地能力。](https://wechat2rss.bestblogs.dev/img-proxy/?k=f9ac89e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FVNz1x8bH8FwFd5UnSRkALhXAIicxUTFEyIWFWqNhIfbfA3hyjq5uBlxd4pIVYHKX30h8XmYhZViaRlhP3T2kqgWfCB7aKL7pwBN6cxicmpHbP0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**直接发给你的Agent就可以配置了，**

提示语

按github .com/LearnPrompt/seedacne-dots 的安装说明，帮我把自己的火山方舟 Seedance Managed Agents接到 OpenAI Dots。

先检查我的账号能不能用 Dots、Sites 和方舟。有现成的 Agent 就复用，按仓库模板完成私有接入，再做一次只读连接检查。需要我登录或授权时再叫我。接通后告诉我去哪打开插件。

先别充值，也别生成图片或视频。

我在 Dots、Muse 和 DeepSeek Harness 桌面端都试过 MA。

用 Dots 可以从上面的接入提示语开始。我的 Harness 桌面端走的是本机桥接，复用 Dots 已有的授权，接上以后我才去做下面这些图和视频。

![这张图分为左右两个区域，左侧是聊天界面的截图，界面中黄色与白色的对话气泡里，详细记录了SMA相关的视频生成实测步骤、操作提示与踩坑说明，明确标注了实测使用的工具版本、生成参数、耗时信息，还提示操作时不要编写大量重复内容、不计费用等注意事项，和文中提到的桌面端SMA实测经历相互对应。右侧是名为“Milk Tea Video Test 2026”的视频播放界面，当前播放画面展示了一杯置于浅色带孔台面上的冰奶茶饮品，杯壁凝有水珠，杯内液体中漂浮着三块方形冰块，视频播放进度条显示当前视频时长仅为6秒。](https://wechat2rss.bestblogs.dev/img-proxy/?k=115d38c4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FVNz1x8bH8Fw3z8icribNMibdyAo0CliadWdWEwGibYKTkx7ka8pTCiayiaIfEKuic9Vw2v2wPck40uH5oXPxD1ssYiabXVRibCecdHzUEiciayzgr22Fk6w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

踩坑的部分说几个典型的，帮你绕过去。

这次有一轮，工具能看见，状态也能查，提交生成却直接报错。我查到方舟控制台有明确的欠费报错。充值后回原任务续了一轮，海报才出来。碰到类似情况，可以先查控制台报错和原任务里有没有产物，再决定要不要重跑。

总的来说，Seedance MA 是一套 API，你把它接进去，那个 Agent 就多了一个带上下文的视频创作能力。你的素材、你的项目、你的对话历史，都在你自己的工作台里。

过去两年我们一直在说「AI 生成」。生成图片，生成视频，生成文案。

「生成」这个词里藏着一个假设，就是每次都从零开始，每次都是一次性的。

但你回忆一下自己真正做出过满意作品的那几次，哪次是一遍过的？

都是改出来的。

开头我说 Muse 和 Grok Bot 的视频体验像临时接了一个接口。其实不只是它们，大多数时间跟 AI 做内容的方式都是这样的，生成，拿走，下次再从头来。

创作恰恰是反过来的。它需要上一轮的失败，需要存下来的参考图，需要改了三版还不满意的脚本，需要你骂完垃圾效果之后还能在原地重写一版。

你改得越多，

就越像是你的。

创作本身就是可以无限积累的。

@ 作者 / 卡尔

---

最后，感谢你看到这里👏如果喜欢这篇文章，不妨顺手给我们*点赞｜在看｜转发｜评论 📣*

如果想第一时间收到推送，不妨给个星标🌟

如果你有更有趣的玩法，欢迎聊聊🤝

更多的内容正在不断填坑中……

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ddfe60e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FYEhakvKZjXmCDLEEW1wClZOVGFURjmibJmciaYLNhp0N55Y6mPiaCj01eV8yzACqDvWDhicbPm07Wu7bboATuKgAbA%2F640%3Fwx_fmt%3Djpeg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2df4b228&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTk3NzYzNw%3D%3D%26mid%3D2247514207%26idx%3D1%26sn%3Db25451aa4ec82f1d842480156d1c7b96)
