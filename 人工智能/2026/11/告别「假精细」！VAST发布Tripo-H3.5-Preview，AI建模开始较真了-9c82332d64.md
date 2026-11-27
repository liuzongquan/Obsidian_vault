---
title: "告别「假精细」！VAST发布Tripo H3.5 Preview，AI建模开始较真了"
source: "机器之心"
category: "人工智能"
score: 80
published: "2026-11-26T19:38:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651076468&idx=1&sn=f93a604b241936b7a44c45d2e29a76ac"
tags: ["Tripo H3.5", "3D生成", "素模评测"]
---

# 告别「假精细」！VAST发布Tripo H3.5 Preview，AI建模开始较真了

VAST 发布高精度3D基座模型 Tripo H3.5 Preview，主张剥离贴图看素模几何质量，称五类评测均排名第一。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651076468&idx=1&sn=f93a604b241936b7a44c45d2e29a76ac)

## 内容

原创 关注AI的 2026-11-26 19:38 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14af6e2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5L8bhP5dIqFdafO8EufBaqGtN4e91lGPXqyqNGXY3xVp98B0yXf7yczHvdfdG3fltdIDzCM3dyAUWdQsE7D7WYF0RdNl6cspE5EVRL0HZbo%2F0%3Fwx_fmt%3Djpeg)

打破 AI 3D 的「虚假精细」。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa0dd775&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKmXPKA19gW889cR13aBX42evqQIRibKlicoCrHPEpT0tQiceNphESCa2eJTqstP8G0yqMTkeMFrOGue6kOyCKdTkA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

编辑｜陈陈

过去一年，AI 3D 生成赛道陷入了一场关于「面数」与「分辨率」的军备竞赛。无论是百万级甚至千万级的三角面数，还是 4096³ 的体素网格与 8K 贴图，似乎只要参数够高、转台渲染足够精美，模型就迈入了「高精度」的门槛。

然而，当这些模型真正走出展示 Demo、走进 3D 打印和游戏美术的真实管线时，现实却往往令人头疼：看似繁复的表面细节，放大后实则是无序的「橘皮」噪点；精美的雕花与文字只停留在贴图表面，剥去色彩后网格模型一片平滑；看似闭合的轮廓背后，隐藏着薄壁坍塌、镂空粘连、非流形边以及逻辑混乱的背面结构。

美术团队依然需要耗费大量时间进行重新拓扑与手工修补，「AI 生成」与「生产可用」之间横亘着一道鸿沟。

近日，VAST（三启万物）推出新一代高精度 3D 基座模型 Tripo H3.5 Preview 版本，正式版也将很快上线。在持续提升生成质量的基础上，Tripo H3.5 Preview 进一步建立了面向实际使用的技术与评估坐标 ——「真实保真（True Fidelity），细节有序（Disciplined Detail）」，将 AI 3D 的竞争标准从「看上去精细」 推进到「细节是否真实、结构是否合理、结果是否可交付」的工程级阶段。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b925c95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqH7THVFD8P2OjTebpjuUP8rZVo8UH8GkaYkOZWicsclBtXafpFRBzV3lTWmVHBShWnVC9YNBibq7pV5rnvnEvSImRkuIk9MYCFfk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

五项核心榜单，每个圆点代表一款模型，全部在剥离贴图和法线贴图后的素模状态下评分。

为验证这一代模型的真实几何水平，VAST 团队在剥离全部贴图与法线贴图的纯素模状态下，将 Tripo H3.5 Preview 与上一代旗舰 Tripo H3.1，以及市面其他五款主流 3D 生成模型的旗舰版本进行了系统对比。在五类独立证据：形状精度（四视图）、形状精度（单视图）、3D 文字可读性、经专业美术标准校准的 Agent 裁判，以及资深 3D 美术师的人类专家盲排上，Tripo H3.5 Preview 均排名第一。

相比单纯提高面数和分辨率，Tripo H3.5 Preview 更强调对参考图的精准还原，以及几何结构的完整性。模型不仅能够保留物体的整体比例、部件关系和局部特征，还能将面部特征、手指、扣件、齿轮、通风口、文字和锐利倒角等细节真正构建到 3D 几何中，减少对纹理贴图的依赖。

在复杂结构处理上，Tripo H3.5 Preview 进一步提升了对桁架、镂空、配件和细小场景元素的还原能力。即使参考图没有展示物体的完整形态，模型也能根据已有信息，对背面和遮挡区域进行合理推断，尽可能保持整体结构的一致性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=096797bf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqFW6RzcqJrVaAiaAekx3YGLicBBcPHia0HicOulcN2mW24IjszJTZpibsf2JQRAdqgibABZX0YvtK2EMUX3N07PTdUnMmCMaZbwNxEOI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tripo H3.5 Preview 生成的复杂花卉雕塑模型，人物、花瓣、藤蔓及底座装饰均呈现出丰富的几何细节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c46bcd86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqEibjO2jbyKsdWOSA7f8bGDI6u8MrkTm3YQTjRQWhpmTicvtFFKUfy1xqC2TJcYV1Z3jPUXbKhwnYjDWzy1TD5K5esZIYCXSCJ34%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aaeb35b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFjtiaev3Zicq27yGYIEf1WOEV41y3G9mAfib3F6QUzwLbZxbyP0iaDRTvk2xXrIvBoib6GhnBI4MgPUNNYSY82AiaencQ5ndhwABv0g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tripo H3.5 Preview 生成的艺术花瓶模型，复杂曲线、镂空结构及交错装饰得到较完整的几何还原。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=681a810d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqHWYSJcZa9EffPsq1ybiaPjdmzNZgRn8xgJHDwsSFcj3sjsDcUQFrHNFM5Mia0fz1EH3l276ogiagFJCLAibwVcBRUxgvGWPMJ1YU0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

更重要的是，Tripo H3.5 Preview 强调细节与整体表面的协调。它既要让关键部位的几何结构足够清晰，也要保证相邻的平滑区域干净、平整，避免无序的表面噪点和粗糙纹理。

Tripo H3.5 Preview 要打破的，正是一味用「更高面数」「更高分辨率」堆砌营造出来的「虚假保真」。

破除 AI 3D 行业「虚假保真」

这背后涉及一个更本质的问题：究竟什么才是真正的高精度 3D 生成？

过去，判断一个 3D 模型是否足够精细，有一个非常直观的办法，就是看它有多少个面。

三角面数越多，似乎就意味着模型能够表达更多细节。体素分辨率越高，也意味着模型可以拥有更精细的空间表达。

这种思路并非完全没有道理。几何表达能力存在上限，模型要呈现细小的结构，确实需要足够的空间分辨率。

但问题在于，表达能力的上限提高，并不意味着模型就真正理解了参考图。

假设让 AI 生成一个拥有复杂雕刻纹饰的摆件。

如果模型只是在表面增加大量细碎的三角面，却没有正确理解纹饰之间的结构关系，最终可能出现一种很奇怪的结果。整体看起来非常复杂，局部却布满随机噪点。原本应该清晰分离的卷草、边缘纹路，可能粘连成一团。平整的器物表面，也可能出现不自然的起伏。

从远处看，这样的模型生成效果足够精细。但当它被放大、旋转，或者进入后续制作流程，问题就会逐渐暴露。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0fdb70b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqFUusk9CicA4MaKgibw5ias3ZvIV3Fz4aJAKibR7DUuia69HWH39MVpfC89uQVq7xa6VU5AibBegn2jYNdPB3zfnYbAwib2FLcAgqrG24%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c22523f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqH3DdGVcCibCSoCOzGZKIQLZjsQkbTE7IJCATfeiaicUUeFzRTZcJAhwE4jwrv4tLRNKdV9Q0icKj0ednHb071WQR0TmaZHS4P7Vpk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对于一件双凤浮雕摆件，Tripo H3.5 Preview 较好地保留了双凤相向的主体构图，凤凰的羽翼、长尾以及周围的卷云纹和珠边装饰都得到了较为清晰的几何呈现。对比市面上其他主流模型（模型 A–E 为五款外部 3D 生成模型的旗舰版本，均开至最高几何质量档位），部分生成结果虽然保留了器物的基本轮廓，但在局部纹饰上出现了简化，部分原本具有明确形态的装饰元素被处理成较为平滑的浮雕区域。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe46bce1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFNcVKlfGiccwicYSknsdUJDWUtVEngTMicrxqbzaHyvttAd6j6KT55o2Kw9UdEmUtYibhYHHgXic318NNPcqAMT7vyd9jyw5ibBV3dE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c298d80&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqGEQwwpEBgzfm58ddpmDVtjc4icGwSKqxzOvzmOTk9hziaBAfibv9NuIHQXPfrMnqA7qw3WMYP0k4E7mhInusOrG8UwG89GHsFJick%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图中为再放大角色的肩部和腰部。Tripo H3.5 Preview 保留羽翼与骷髅的装饰层次，并让链条、腰扣和筒状挂件各自有明确轮廓。

这也是 Tripo H3.5 Preview 试图改变的地方。

它不再把单纯增加几何密度当作高保真的充分条件，而是强调真实保真、细节有序，并且符合物体本身的结构逻辑。

这套理念可以从三个层面理解。

首先是「忠于参考」：准确还原比例、部件与特征。

模型需要准确理解输入图片中的整体比例、部件关系和局部特征。无论是人物的面部轮廓、机械设备上的齿轮，还是建筑表面的镂空结构，都需要在三维空间中得到合理表达。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a2e4275&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqHWCicJe6RAsupeibKDum4ibliacctUDjAFEDgPWp0tuHjqCOVYrGsHgQcyeicRgZHkOPVtUeOLypQCibk2PHrOYf9zXWwicsicVW4Eiav0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tripo H3.5 Preview 对三维几何结构的真实还原能力，细节清晰、还原度高

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8312927&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F5L8bhP5dIqFO7dzDPtDel03eIhiazaR6La70QMVTTPlyJNFzTS19rxEoNZR5t1j1raEYO20CHyVprVibuI9rHWvyHHic4HELuicCYq6ou8iaEzX8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f47fecf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqESyFtCLOeOU3Ztm7LjmNCKAQLyUW5Q7ZdNtglOjqgTSqAK9I3UBCAvRtu9WnqS2w0h4K265icShibGqFhy5SCvem8fhfQlTHXN0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

雕塑表面分布着大量人物、马匹、建筑构件和装饰纹样。不同元素彼此交错，有大量细小的浮雕和镂空细节。H3.5 Preview 即使面对密集的几何细节，各部分仍然具有较好的辨识度，整体立体感和雕刻感也得到了保留。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7ad6bd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqHdSpNO0Aq9RHNt7L4L7rjJkxraqPUXyCLWRS6oicwiaGyEP8tfGtZU0RAodrFO5tEOfA1Al7lvBfDsc1GsMdewSZmF6DqjK1nh8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

忠于几何：细节存在于网格结构中，而非贴图上。

真正的细节应该存在于模型本身的几何结构中，而不只是依赖纹理贴图。比如一件机械装备上的凸起扣件、一个雕塑上的浮雕纹饰，或者产品表面的文字和 Logo，如果它们只是被画在贴图上，就不意味着模型真的拥有对应的立体结构。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2a5fdaa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqGyw1odnK2hiafupCf9RWRTBlxayAd8CZ5NAic7vOwOTLhIzAbHUURfnDo0n9OYJl7hia4P8f6wNI2NGuUzWX2DAy4Pgo02FQuCic8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tripo H3.5 Preview 能精准还原参考图中的对应语义细节，比如文字部分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fb4452f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F5L8bhP5dIqFyn8V81Za7qMgqMhibrME4AJBTnAnyd12AyEdNgvb2IlDExH8UYZVjfTicqhTweibNqm4AVOEsXbWNqxoLWeZHIPMssAw64jBAJw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

一个直观的检验方式是：剥掉贴图后，让 OCR 模型直接去读素模上的浮雕文字（浮雕文字对精细几何几乎没有容错空间。去掉贴图之后，字只有真的雕在表面上，OCR 才能认出来）。在覆盖 100 余件物体、6775 个字符的测试中，H3.5 Preview 的字符识别率达到 90.7%，而上一代 H3.1 为 46.1%，输入原图本身的识别上限为 97.15%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2796218f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFBD77Z7tG0MINpzHgekFyT6QjCNT1zvA9Yl08ktEGhvG86en93zGbKHd954PW8VGeib62HWdaySxmVlmbias1XzdD7buIdPaAuw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

无贴图网格经 OCR 引擎识别后，参考文本中每个字符的识别去向。幻觉字符指 OCR 读出但原文中不存在的多余字符。

最后是忠于生产：干净、闭合、可用的网格。

生成结果不能只满足视觉展示，还需要拥有干净、闭合、可用的网格结构，尽可能减少后续修复工作，让模型能够进入 3D 打印切片和数字资产生产管线。

除了上述三个层面的「真实保真」，AI 3D 模型亦需要遵从一条贯穿始终的「细节有序」原则。

因为对于 3D 生成而言，真正困难的事情之一，是如何在还原精细结构的同时，保持其他区域的干净和平整。

例如，一个天文仪器可能同时包含大量细小的齿轮、部件和复杂连接件，也包含大面积平整的外壳。模型既要把前者表达清楚，又不能让后者出现无意义的表面噪点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b44e4341&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqHHZuQicLnN2mnib4EeibNiaicw3ictjDl3S9BA7fvOnF1zqmZKtsdAicGgo1Ysh0LVNlhPn0yJricr0WBHw2qITcxwro7yib6TaUrR9yXM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

面对结构复杂的天文仪器，H3.5 Preview 不仅还原了参考图中的球体、环形支架和底座等主体结构，还能根据各部件之间的空间关系，合理推断不同角度下的结构布局。即使是参考图中不易观察到的背面、底部和内部支撑结构，也能生成相对完整、连贯的几何形态，保留各层环形结构之间的穿插关系。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fbeae52d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqEN4qNvQzAiaNoouq52e9YA2P1ZSjf6Wu0yJiaXfwRKQ1StyqaJTkiaMTeWLyibzVBuo9WV5TOkGgLZVNDib21cdwBxicrd5xj00R5lw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

H3.5 Preview 强调在关键语义区域保留清晰、可识别的精细几何，同时让相邻的平滑表面保持干净、平整。面部特征、手指、扣件、齿轮、通风口、文字和锐利倒角等细节，都属于需要重点表达的对象。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c378c09a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFp974wjxsFTkkX6WmjPbEqmBGmQfHoJOIdCK2KsCzV8cI3HJ6hcn3IoDiaIj8OBArJsMrUmoSLmrag3crMV05bH5FicwicsD6QV4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

H3.5 Preview 不仅还原了人物的整体姿态、面部轮廓和服饰褶皱，还清晰呈现了翅膀上层层交叠的羽毛、手指等细微结构，以及底座上的浮雕装饰。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2873b9cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqFJGD70lOulEpzKffnbX8KqSicswIVkWlK1lspAqT28EMQuYctz9e4uZW8vNFcCeWmEt2omVBNyxvNibcliaCFMhtbPM0KxEIXVO4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

评测结果也验证了这一点。Tripo H3.5 Preview 的细节呈现大幅领先市面其他模型，且兼顾了表面的整洁度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62fbfb17&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqHN5vSecHBQrY8sNG102xkBHWuUeaWz7RlHZ5RRN9JPgyKjP5q8rUX0Z3fpcZYDqEXa1ISjfFnTfWIHWLwk62D4IwxqmyyHuMA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

横轴为几何细节丰富度，纵轴为表面整洁度。测试显示各模型在 Agent 裁判对 “几何细节” 与 “表面整洁度” 两类检查项上的通过率，气泡面积代表单网格三角面数中位数。折线连接在双轴上不被任何其他模型同时超越的帕累托最优（Pareto Frontier）模型。

这种能力背后，实际上是模型对三维结构的理解能力。

因为生成一个复杂物体，不只是把图片中的像素转换成立体表面，还需要判断哪些地方应该凸起，哪些地方应该凹陷，哪些结构彼此独立，哪些部分需要连接，以及不同部件之间应该保持怎样的空间关系。

Tripo H3.5 Preview 能够生成原生水密体，并配套推出可打印检测与自动修复功能。

此前，Tripo 系列模型已经在游戏、3D 打印等实际生产场景中得到应用，H3.5 Preview 则在此基础上进一步提升高精度资产的高保真质量，让生成结果更好地满足专业制作和工程应用的要求。

几何越精细，越考验模型对整体形体的把握。Tripo 在几代模型迭代中逐渐积累的技术壁垒，就在于能够判断哪些几何变化真正提升了还原度，哪些只是在增加表面噪声，并以此不断调整技术路线。

这也是 Tripo 一直遵循的技术哲学：不盲目追求数字上的增长，而是让每一次技术迭代都真正转化为几何质量和生产可用性的提升。

从生成到交付，3D 打印和游戏生产率先落地

衡量一个 AI 3D 模型，最终要看它能不能进入真实的生产环节。工业级 3D 打印和游戏高模这两个核心场景，恰好都对「真实」和「可交付」要求最苛刻。

3D 打印：把「能不能打」提前到生成环节。

3D 打印对模型几乎零容忍。网格不闭合会切片失败，非流形边会让路径出错，壁太薄打出来一碰就断。过去，AI 生成的模型往往要在多个软件之间来回导出、检查、修补，才能真正上机。

这次，VAST 把这一步做进了生成工作流里。与 H3.5 Preview 同步上线的「可打印检测」能按目标尺寸检出薄壁、水密性和非流形边，生成完成后直接看结果，不用先导出、换切片软件、再回头改。「自动修复」则能一键修补孔洞和非流形边，并根据打印工艺和尺寸调整壁厚，修完仍在同一份文件里，不需要跨软件重导。

链路上，该工作流支持 STL、OBJ、3MF 导出，可按目标尺寸生成，适配桌面 FDM、光固化与全彩设备，并直连 Bambu Studio 等切片工具。

产业生态方面，Tripo 已与多家 3D 打印硬件厂商展开合作，2024 年底便已接入拓竹 MakerWorld，打通 AI 生成、切片和打印流程。2026 年 7 月，Tripo 与黑格科技达成战略合作，将全彩内容引擎接入 HeyVerse 平台。此外，纵维立方、创想三维、爱乐酷等厂商也已接入 Tripo 生态。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16773c8f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqEzM4SibbmiczYibTocz10icgziay1OSGbVx5FBHXkRfQL3SxSuLhRlz4v7CCEiaaAARP6Pia2du45RKnibqqQrFxW3z1mrCGo3FH66Luc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tripo H3.5 Preview 生成的天使雕塑 3D 模型，羽翼、服饰褶皱及底部螺旋结构等细节得到充分还原。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d60332e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F5L8bhP5dIqHTzrfupD7wkwPgCcAqbuOibIOGBCxWkWolHaHOuUsDrgbRiavlB3arm6T5DCEVH52RYtcesiaEzFauIo8Uib1B1plfkEwxJK2DJPk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

再看游戏高模资产。

游戏美术生产中，高精度模型往往需要大量人工雕刻和细节补充。尤其是 3A 游戏中的角色、武器、装备和场景资产，复杂的几何结构与丰富的局部细节，对建模人员提出了很高要求。

部分 3A 游戏高模资产的单件制作成本可达数万元至十多万元。

H3.5 Preview 希望将其中耗时较长的对图和补形工作前置到 AI 生成阶段。

例如，角色面部的五官轮廓、盔甲上的浮雕、武器上的齿轮与镂空结构，以及装备之间的连接关系，都需要在几何层面得到合理表达。

另一个值得关注的能力，是对不可见部位的推断。

游戏资产通常需要从多个角度进行观察和使用。如果模型只还原了正面，背面却存在结构错误，后续仍然需要美术人员重新补齐。

H3.5 Preview 通过参考图中的已有信息，推断未展示区域的合理几何结构，减少后续二次建模工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=91254ed1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqG30XUvqDtiaXibTd8pfBa0y8nHPVUc6slontDuddjV7rPdjT28xYLCu7A04jiaYnWYNMFbpmgTJ52KkugzdbQ5cum7AxcObQlLlo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

H3.5 Preview 根据单张人物参考图推断背部、侧面及顶部结构，补全不可见区域的几何细节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=203708c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqG1wC66GqecINlnnialVKISVBbkhmYlia4ricJX7wJM4XWfYBlT6jldA8sA065icQ7SicI5SvcVhpCKrcZRic0eYmpJEgQfsb6V9ozaY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e182fd60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqGGib82R433ZIO2590VtDpp35TyLz3sMRRbPHayLwpP3O6xmkfWNk7Ie3c0GeBNHAS3c0e6fibEdWoI5WgVgBVCphEQGyVtNybmo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

游戏武器和装备往往包含大量精密的机械结构，对模型的几何表达能力提出了较高要求。H3.5 Preview 不仅还原了两侧羽翼的对称形态，还保留了羽片之间的层叠关系、连接支架、细长金属构件以及中央的齿轮传动结构。尤其是羽翼根部密集的机械组件和不同部件之间的连接关系，都得到了较为清晰的呈现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89e8ef29&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5L8bhP5dIqGFQVw0EzbvngKadlibkzia0IZ4rl2ncwOol46psg6siciaMYg7mibRXpxo9phxYeor3wH4KnP2eNh4FSe6SxRetwKGbaj148ibKiaJd0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

生成之后，Tripo 还提供智能重拓扑、智能拆件、8K 贴图和绑骨动画等能力，并通过 Blender、Unreal、Maya 等 DCC 插件衔接现有制作管线。

这条路线已经有一些产业实践。

网易《蛋仔派对》于 2025 年 9 月接入 Tripo，网易《燕云十六声》则基于 Tripo API 推出「万物太极」玩法。此外，Tripo Studio 也为腾讯、拳头游戏、育碧等游戏厂商提供从概念生成到动画绑定的专业能力支持。

从模型能力到生产力，Tripo 打通 AI 3D 专业工作流

目前，Tripo 已经形成 H 系列和 P 系列两条基础模型产品线。

H 系列定位高精度模型，重点解决复杂几何结构、精细细节和高保真还原问题，H3.5 Preview 是此次推出的最新版本，主要面向对精度要求较高的场景。

P 系列则更加关注生成效率和生产级拓扑。当前旗舰版本 P2.0 基于 Nexus 架构，能够直接生成具有稳定拓扑结构的 3D 网格，生成速度达到秒级，可用于游戏引擎、UGC 创作和实时渲染等场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e130c4e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqGlZQ2gprGiaygCuDLs3dsgJR4Ymx0qOKIUkMAWMzciat9NMygGQgpQ2FUdTDGaKtFtgELYCp5VY0CtKSpyv8cveOsDBibSZLPWMw%2F640%3Fwx_fmt%3Dwebp%26animated%3D1%26from%3Dappmsg)

Tripo P2.0 专为重视整洁网格和有限网格预算的游戏及互动体验打造。

两款高性能基座模型构成了底层支撑，也为 AI 能力进一步延伸至专业生产场景打下基础。

一直以来，VAST 希望让每个人的创意都能被转化为真实作品，并有机会走出个人创作空间，被更多人看见、体验和使用。

然而，专业 3D 创作远不止生成一个模型，它涉及需求理解、任务规划、工具调用和反复修改，每个环节都需要专业知识与创作者的判断。

AI 要真正参与专业 3D 生产，需要多种能力协同推进：创作者负责定义目标、把握审美和品质；智能体负责理解意图、拆解任务，并通过代码和工具执行具体操作；3D 基座模型则负责生成和处理几何、拓扑与材质，提供专业的三维资产能力。

这种协作关系，也构成了 Tripo Agents 的设计思路。

在 3D 基座模型之上，VAST 推出了三款 Tripo Agents：

* Tripo 智能画布（Agentic Canvas）：能够将灵感、参考图或存量资产转化为「可视、可控、可复用」的 3D 生产管线。
* Tripo・无限之心：首个 3D 智能操作系统，将 AI 能力原生融入 Blender，为专业创作者提供一体化的智能 3D 工作台。
* Polipop：首个面向 3D 打印的智能体，通过自然语言和多模态交互，将创意转化为可打印模型，并完成结构优化与打印前准备。

三款 Agent 将 AI 能力带入不同的专业生产环境，让智能体能够理解具体的项目上下文，并围绕创作目标持续推进任务。无论是画布中的资产、节点与参数，Blender 中的场景与对象，还是 3D 打印涉及的尺寸、结构和装配约束，都能成为智能体执行任务的依据。创作者可以随时查看进度、调整方案或接管操作，智能体则能够基于已有信息继续完成后续工作，让创作过程更加连贯，也让跑通的工作流得以沉淀和复用。

在更大的技术布局中，VAST 还在持续探索 3D 与世界模型的结合。

2026 年 10 月，VAST 推出并开源了 [EdenLive](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651063676&idx=1&sn=a4814af1afbdc7ce1c9f6b582eb9bfac&scene=21#wechat_redirect)。这是 Project Eden 项目最新里程碑成果，定位为流式实时世界模型。

EdenLive 将真实街景画面，转换成梵高《星空》式的视觉风格。

在单张 Nvidia RTX 5090、5B 参数模型、720P 的配置下，EdenLive 的实时帧率超过 24 FPS，并支持分钟级长程连贯演进。

Project Eden 的一个重要设计，是将底层状态推演与视觉呈现原生解耦。这使得环境能够长期持续演进，场景可以自由复用，也支持多人交互并发。

这些成果背后是 VAST 在 3D 原生技术和世界模型方向的长期积累。

在底层算法上，VAST 持续探索 3D 原生表征与几何生成技术。2025 年，公司推出自研 H 系列核心技术底座 SparseFlex，并将相关研究发表于 ICCV 2025。

在数据和工程方面，VAST 拥有大规模 3D 原生数据资产库、自研训练与推理基础设施，以及将研究原型转化为稳定线上服务的工程体系。

这种积累也体现在持续的研究产出上。目前，VAST 累计开源项目超过 50 个，拥有 60 余篇顶会论文和 3.5 万多个 GitHub Stars。团队核心成员来自海内外顶尖高校和头部企业，兼具基础研究与产业工程经验。

在国际学术与产业舞台上，VAST 也持续扩大影响力。SIGGRAPH 2026 期间，VAST 作为唯一中国企业登上 Keynote，与迪士尼、NVIDIA、Bolt Graphics 同台，并在 Real-Time Live! 环节获得 Best in Show 评委选择奖。

结语：AI 3D 需要一把新尺子

过去，行业习惯用更高面数、更高分辨率来证明模型升级。但参数增长不等于真实还原，数字上的提升，也不一定意味着模型质量的进步。

Tripo H3.5 Preview 将竞争标准从「盲目砌高面数、空间分辨率等单一指标」，推进到更本质的问题上：追求「真实保真」才能更好地实现产业落地。

毕竟对于打印工程师和游戏美术来说，一个好模型的定义从来都很简单：拿过来，就能用。

从更长远的视角看，这也是 AI 3D 技术走向产业应用的关键一步。当 AI 不仅能够生成高质量的三维资产，还能理解空间结构、参与专业生产，并进一步与世界模型结合，让三维环境持续演进，3D 就不再只是展示内容的载体，也将成为 AI 理解物理世界、与现实世界建立联系的重要基础。

© THE END

转载请联系本公众号获得授权

投稿或寻求报道：liyazhou@jiqizhixin.com

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=45dca73a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA3MzI4MjgzMw%3D%3D%26mid%3D2651076468%26idx%3D1%26sn%3Df93a604b241936b7a44c45d2e29a76ac)
