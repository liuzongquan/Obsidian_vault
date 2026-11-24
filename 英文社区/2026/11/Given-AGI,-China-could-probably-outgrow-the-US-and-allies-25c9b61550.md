---
title: "Given AGI, China could probably outgrow the US and allies"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-11-25T00:00:45+08:00"
link: "https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies"
tags: ["AGI经济", "中美增长"]
---

# Given AGI, China could probably outgrow the US and allies

LessWrong文章推演AGI替代劳动力后中美经济增速差异，取决于起点规模与再投资率。

[阅读原文](https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies)

## 内容

### Summary

* Once AIs and robots can replace workers, every economy's autonomous sector grows at about the same rate. How large each economy becomes then depends on where it starts and how much of its new output it reinvests.
* If every economy reinvests equally, the US alone ends up about a fifth the size of China, and the US and its allies about 0.7 of it. A one-year technology lead and trade with other countries bring the US and its allies roughly level with China.
* If the US and its allies remain free, democratic societies, they will likely have a lower saving rate than China, whether China becomes AI-controlled or merely retains its authoritarian character. If China reinvests 90% of its new output and they reinvest 50%, China overtakes them within three and a half to five years across the cases I consider.
* China's chip disadvantage slows it only if AI workers need much more compute than I expect.

In this post I consider what economic competition between China and the US and its allies would look like once digital workers and robots can replace human labor. I assume AI does not give either side a decisive strategic advantage early on. That could be because superintelligence does not quickly deliver radically new technologies, because the two sides agree not to pursue them, or because pursuing them is too dangerous. The competition then comes down to how large each side's economy can grow.

## With full reinvestment, every country grows at the same rate

Consider first a single country growing as fast as it can. I studied this for the US in [Part 1](https://www.lesswrong.com/posts/rpqGWRoRWvqJ4Hqgn/the-ai-industrial-explosion-part-1-maximum-growth-rates-with) and [Part 2](https://www.lesswrong.com/posts/HHrwDFhwZFmACeBRS/the-ai-industrial-explosion-part-2-transition-dynamics) of the AI Industrial Explosion series, but the basic conclusions apply to any country.

Once AIs and robots can replace human workers, robots and the physical goods they make can be produced autonomously, so physical production can grow exponentially. Under a range of assumptions, I found that current technology lets such an autonomous sector double roughly every year. Countries that use the same technology efficiently would all grow at this rate, whatever their economies look like today. Differences in energy and mineral resources could change it a little, and I ignore them here.

Most of today's output is not useful for building the autonomous sector or is consumed, so there is a lag before the economy reaches exponential growth. Economic output can be approximately written as a constant sector plus a much smaller autonomous sector growing exponentially,

where is the country's production today, is the growth rate of the autonomous sector, and is set by how much of today's output goes into building the autonomous sector. The autonomous sector always expands rapidly, but while it remains a small fraction of the economy, overall growth stays slow. Overall growth takes off once the autonomous sector becomes comparable in output to the rest of the economy.

Figure 1 compares this approximation with my full input-output model for the US, which tracks what every sector buys from every other. Consumption and net exports are held at today's levels and everything else is reinvested, as in [Part 2](https://www.lesswrong.com/posts/HHrwDFhwZFmACeBRS/the-ai-industrial-explosion-part-2-transition-dynamics):

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/vvxX6XXf8wsmAyMDC/puwz4h1nbjnflyogh79m)

*Figure 1. US output under full reinvestment.*

In the long run the exponential term dominates, so

where

is the starting size of the autonomous sector.

If each country reinvests all of its autonomous sector's output, every autonomous sector expands at the same rate, so any two countries' outputs approach a fixed ratio,

## With full reinvestment and consumption held fixed, China ends up several times the size of the US

At present, China's economy is somewhat larger than America's and about half the size of the US and its allies (the EU, Japan, the UK, South Korea, Canada, Mexico, Australia, Taiwan, Switzerland, and Norway) combined (all quantities in trillion 2025 USD, valued at US prices):

| Economy | Production, | Net exports | Domestic final demand |
| --- | --- | --- | --- |
| US | 31.4 | -1.15 | 32.6 |
| US and allies | 81.9 | -0.73 | 82.6 |
| China | 41.0 | 2.09 | 38.9 |

If every economy had the same , they would keep these proportions as they grew. But differs between countries, for two reasons. Countries differ in what they produce, and so in how much of their output is the machinery, materials, and construction required for building the autonomous sector. They also differ in what fraction of their output is consumed rather than invested. While consumption could theoretically be cut below present-day levels in order to increase economic growth, I assume that this does not occur, as I expect it to be politically costly.

To estimate for the US, the US and its allies, and China, I solve their input-output tables with consumption and net exports held at today's levels and all new output reinvested. I find (with all values in trillion 2025 USD):

| Economy |  |  | relative to China |
| --- | --- | --- | --- |
| US | 0.043 | 1.35 | 0.21 |
| US and allies | 0.055 | 4.54 | 0.72 |
| China | 0.154 | 6.32 | 1.00 |

The exact values are sensitive to the data used. In the appendix I run sensitivity checks and find that the size of the US and its allies relative to China varies between 0.55 and 0.79, depending mainly on how China's output is valued in dollars.

China ends up so much larger than the US and its allies mainly because it invests a much larger share of its output than Western countries. In the 2026 data, 41% of China's domestic final demand is invested, against 23% for the US and 24% for the US and its allies. As a result, China can redirect much more of its output towards building the autonomous sector without cutting consumption. If every economy instead reinvested all of its output, including what it consumes today, the US and its allies would do much better:

| Case | US relative to China | US and allies relative to China |
| --- | --- | --- |
| Today's domestic final demand | 0.84 | 2.13 |
| All output reinvested, including today's consumption | 0.50 | 1.48 |

But this doesn't fully account for the difference; China also benefits from having a higher fraction of its output in the manufactured goods and construction needed for building the autonomous sector.

## Countries that persistently reinvest more come to dominate

We have seen that if countries grow as fast as they can while keeping today's consumption, China ends up several times the size of the US and somewhat larger than the US and its allies combined, in large part because it already invests much more of its output. In this picture, though, relative sizes are fixed once the exponential takes over. Everyone gets much richer, and the ranking shifts a bit because of how today's output is allocated, but is otherwise preserved.

However, countries will not reinvest all of the output of the autonomous sector. The point of building more industry is ultimately to use what it produces, whether as consumption, for military purposes, or for something else. Suppose a country keeps today's consumption and reinvests a fraction of its new output, the output of its autonomous sector. Because applies only to new output, the share of the whole economy's output that is invested starts near today's level and rises toward as the autonomous sector comes to dominate. Since the two converge, is the long-run saving rate. The country's growth rate is then reduced to roughly , so

and the ratio of two countries' outputs changes over time,

In the long run, the country that reinvests the larger share of its new output grows faster and overcomes any initial disadvantage. Consider, for example, an autonomous sector that doubles every year under full reinvestment. If one country reinvests all of its new output and another reinvests half, the first doubles in size relative to the second every two years.

## China could keep reinvesting more than the US

Whoever controls an economy's output decides how much of it is reinvested. They can put it into capital that raises future production, or use it now for consumption. If the US remains a free, democratic society, it will likely have a lower saving rate than China, whether China becomes AI-controlled or merely retains its authoritarian character.

The controllers of an AI-controlled state may care very little about the welfare of their citizens, except insofar as it motivates workers to produce more or reduces the need to spend on coercion. As the economy automates, workers become a burden once a robot costs less than keeping one of them alive. Such a state could achieve an extremely high saving rate, approaching 100% as the last workers are killed. Even before this stage it could control its population very closely, since cheap AI labor can read every message, watch every camera, and punish people directly.

This holds for any state controlled by a misaligned, power-seeking AI; human states could not match their saving rates without extreme coercion. Here I am most interested in the case where the US and its allies retain something resembling a free and democratic society, in which case competition with an AI-controlled China would be very difficult. China would face similar difficulties competing with an AI-controlled US, although it would at least start with an industrial lead.

We can also ask what would happen if neither country ends up controlled by a misaligned system. It then comes down to the differences in political structure between the two countries, and how those would evolve with increasingly powerful AI systems.

In China the state already has substantial control over the economy, and has used this to sustain higher saving rates, among other policy objectives. I expect AI systems to enable more extensive control. Today the state's reach is limited both by the expensive labor required to for monitoring, and by difficulties trusting officials with such powers. Cheap AI labor removes both limits, with AIs watching citizens and officials alike and faithfully executing the center's decisions. The split between consumption and investment would then be largely the leadership's choice.

High saving rates imposed by authoritarian states are not new. China has sustained much higher saving rates than the US for decades, and the Soviet Union also invested heavily. But historically, state-imposed saving weakened people's incentive to work, and central planners often invested incompetently or corruptly. Such problems are substantially diminished as AI control of the economy increases, since AIs work because they are programmed to, and planning could be done by the AIs themselves or through quasi-market mechanisms among them.

I think it is likely that China's leadership would converge on reinvesting most of its new output. That would maximize national strength and competitiveness over the long run, and consumption would still grow quickly by present-day standards, though slowly compared with what would be possible. The leadership could of course instead divert output to near-term goals such as taking Taiwan, even at the expense of future growth, or make decisions that look foolish in hindsight. But by default I expect it to settle on a saving rate that is very high by present-day standards, given its extensive control over the economy.

In a free society, saving decisions are made through a mixture of individual and government choices. Households and investors decide what happens to most of the output, and they ultimately want consumption. In the standard picture, which I discuss in [Part 1](https://www.lesswrong.com/posts/rpqGWRoRWvqJ4Hqgn/the-ai-industrial-explosion-part-1-maximum-growth-rates-with), actors have concave utility functions over consumption and discount the future. At these high growth rates the discount rate becomes irrelevant, and standard economic models predict that a large fraction of income would be saved. As an illustration I will use 50 percent of new output, perhaps somewhat lower than naive economic models predict but much higher than the contemporary saving rate, which is about 23%.

Of course, individuals in the economy will vary in their saving rates, and some may want to save very heavily. They would in theory come to dominate the economy, but that economy would be much smaller than if the US as a whole saved at the same rate, because they would start with only a small fraction of it. It is also unclear whether a free and democratic country would allow a small group of investors to end up controlling most of its economy, when it could prevent this through taxation and redistribution. Even if it did, their resources would be available for military power only insofar as the government redirected them.

Democratic countries could, in theory, reinvest more in response to competition, if this came to be seen as a military necessity. It would require the government to sustain very high tax rates and use them to keep funding autonomous production, so that essentially most of the economy's productive resources were given to the government to keep reinvesting. That output comes out of what voters would otherwise consume, and they would have to keep agreeing to that for years. In practice I think this would be difficult for a free, democratic state competing with a substantially more coercive and extractive one.

As an example, suppose that China reinvests 90% of its new output and the US reinvests 50%. Every time the US doubles in size, China grows by a factor of , so China's lead grows by a factor of about 1.7 with each US doubling. Figure 2 shows the resulting paths. I use the constant-plus-autonomous approximation with and from the tables above, and assume an autonomous sector that doubles every year under full reinvestment:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/vvxX6XXf8wsmAyMDC/prfxqmxqko9nmo4cq9bi)

*Figure 2. Output when China reinvests more than the US and its allies.*

So far I have assumed that an expansionist country would choose to reinvest its output. In theory it could instead invest in military assets today at the cost of weakening its long-term military power. I think this is unlikely to be the right choice for a country that can sustain higher growth rates in the long run. Whatever military advantage it has today, it will have a larger one in the future. Furthermore, nuclear deterrence makes it difficult to translate small differences in power into decisive outcomes, while long-term growth eventually allows much greater differences in power.

In any case, both acquiring military power now and reinvesting for future military power require redirecting output away from civilian consumers. This seems most challenging for a free, democratic society and most straightforward for an AI-controlled one, with an autocratic state that is AI-enabled but not totally AI-controlled falling somewhere in between.

## A technological advantage cannot overcome a persistent difference in long-run saving rates

Suppose the US can deploy autonomous AIs and robots at , but China cannot until a time later. Naively this shifts China's trajectory back by , so that its autonomous sector becomes

smaller by a factor of . With full reinvestment and an autonomous sector that doubles every year, each year of lag would halve China's size. But if China has a higher long-run saving rate, this merely delays the point at which China overtakes the US.

The lag is set by the technological differences between the US and China in aggregate, which depend on robotics and infrastructure as well as AI. If the US is ahead in AI but behind in robotics, the lag is shorter than AI alone would suggest. China also benefits as a fast follower. Some US R&D will reach it even if the US keeps much of it secret.

China can also start its build-out before it has the technology, since seeing this kind of growth happen in the US lets it invest with confidence. As a simple model, imagine that during the lag China's existing economy builds an additional copies of its initial autonomous sector, in anticipation of the soon-to-be-developed AI that will allow it to run them profitably. The lag would then cost only a factor of

With full reinvestment and an autonomous sector that doubles every year, a one-year lag costs China only a factor of 1.2 and a two-year lag a factor of 1.7, whereas sitting idle would cost factors of 2 and 4 respectively. This formula is highly simplified, but the full input-output model gives similar results.

Figure 3 shows the effect of a one- or two-year lag, with and without this pre-investment:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/vvxX6XXf8wsmAyMDC/aihdwscroueowuecjdy5)

*Figure 3. Output when China starts one or two years late.*

With equal long-run saving rates, a lag matters. Except for a one-year lag with pre-investment, China ends up smaller than the US and its allies, though it stays larger than the US alone. With China saving more, a lag only delays the point at which it overtakes them.

Technological progress during the build-out could in principle keep the US ahead. Suppose China follows the same technological trajectory as the US, a time behind. At any moment the US grows at and China at , so the US keeps pace only if

With China reinvesting 90% and the US 50%, and a one-year lag, the growth rate would have to rise by a factor of 1.8 every year, indefinitely. Since cannot rise without limit for physical production, shared technological progress cannot keep the US ahead.

In the long run, if asymptotes to some and China is behind the US in reaching it, this only reduces China's trajectory by a factor of . Meanwhile, the faster the growth rate, the bigger the saving advantage, since China's lead grows at a rate .

Of course, initially the US can gain an advantage by temporarily having a higher growth rate. The longer the lag, the larger this temporary advantage. But it lasts only while the growth rate keeps rising fast enough to satisfy the inequality. Once the growth rate levels off, China grows faster than the US.

## China's chip disadvantage somewhat slows its physical build-out

So far I have based the calculations on sector-level input-output tables. These average over a lot of detail in the economy. Producing modern chips, for instance, requires a range of specialized parts and tools, which are all bundled together at the sector level. Chips themselves are hidden inside a broader electronics sector, which overstates how easily China, which cannot yet make the most advanced chips, could build them.

To understand the extent to which this matters, in [Part 6](https://defensesindepth.bio/the-ai-industrial-explosion-part-6-choke-points-to-growth/) of my AI Industrial Explosion series I built out more detailed supply chains for chips, robots, and power, as these are the sectors currently pointed to as potential sources of lag or as having substantial geopolitical importance. The table compares the sector-level and detailed calculations as I vary the compute needed to run an AI worker and whether China can import chips:

| Assumptions | US's relative to China | US and allies' relative to China |
| --- | --- | --- |
| Sector-level supply chains |  |  |
| FLOP/s per worker | 0.21 | 0.72 |
| FLOP/s per worker (baseline) | 0.21 | 0.72 |
| FLOP/s per worker | 0.22 | 0.73 |
| Detailed supply chains |  |  |
| FLOP/s per worker | 0.21 | 0.70 |
| FLOP/s per worker | 0.22 | 0.75 |
| FLOP/s per worker | 0.40 | 1.35 |
| FLOP/s per worker, no Chinese chip imports | 0.46 | 1.53 |

At the sector level, the compute needed to replace a worker makes almost no difference, because the sector level does not capture how hard chips are to make. With the more detailed supply chains, at FLOP/s per worker or lower, chips are abundant and are not an impediment to industrial growth in either the US or China. However, if AI workers are more expensive, at FLOP/s, the Chinese chip disadvantage does somewhat slow its growth, and this becomes an even greater impediment if China cannot import chips over the next few years.

The effect of compute therefore depends on how cheaply AIs can replace human workers, which I discuss in [When they can perform a task, AIs are much cheaper than humans](https://defensesindepth.bio/when-they-can-perform-a-task-ais-are-much-cheaper-than-humans/). My overall take is that once the technology is mature, an AI worker will probably need FLOP/s or less. Given how fast AI progress has been, even if AI workers are initially more expensive, I don't expect that to last very long.

The US chip advantage is also only temporary. Chips are produced by an industrial base, and China's is larger than the US's. Figure 4 shows a race for compute, in which each side puts everything it invests into having as much compute running as possible by a given year. The dotted lines are the case where China cannot build the EUV lithography machines used to make the most advanced chips:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/vvxX6XXf8wsmAyMDC/i8bcfb1ucyhfft6d9cgi)

*Figure 4. Compute in a race to have the most running by a given year.*

The US and its allies start with many times China's compute, but the lead lasts only a few years and in a longer race, compute tracks the size of the industrial base. With the saving gap, China's lead in compute keeps growing.

## US trade with the rest of the world narrows China's lead but probably does not close it

The rest of the world makes up about a fifth of world GDP at market exchange rates, and nearly two-fifths after adjusting for prices, split between many countries:
[[1]](https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies#fn-MGxd8omwNShoqperA-1)

| Share of world (%) | GDP: Market exchange rates | GDP: Price-adjusted | Investment: Market exchange rates | Investment: Price-adjusted | Equipment output: Market exchange rates |
| --- | --- | --- | --- | --- | --- |
| US | 26.9 | 14.7 | 22.3 | 13.1 | 9.8 |
| US allies | 33.2 | 26.4 | 29.0 | 21.4 | 30.2 |
| China | 17.6 | 20.2 | 27.2 | 28.3 | 43.8 |
| India | 3.9 | 8.8 | 5.0 | 10.0 | 3.4 |
| Russia | 1.8 | 3.4 | 2.0 | 1.7 | 1.3 |
| Southeast Asia | 3.7 | 6.4 | 3.7 | 8.0 | 4.2 |
| Latin America excluding Mexico | 4.4 | 5.5 | 3.0 | 3.8 | 1.1 |
| Other | 8.6 | 14.5 | 8.0 | 13.8 | 6.1 |

Other countries are unlikely to change the balance of power much by joining either side. The US acting as a bloc with its allies is already optimistic, since I expect their efficacy to be hampered through imperfect coordination. Other countries, like India or those in Latin America, would cooperate less still. China has even fewer natural partners; even Russia, the largest plausible option, is only 10% of China's size at market exchange rates.

If the US and its allies act as a bloc, trade within it does not change the balance. Trade with third countries does. In a competitive market the bloc would gain little from it, since goods would trade at what they cost to make, but it would probably have two advantages:

1. Digital workers. While compute is scarce, digital workers sell for far more than they cost to run. Third countries have about 380 million jobs that can be done remotely, paying about 3 trillion dollars a year, and I estimate they would buy half to one trillion dollars' worth a year for the two to three years that compute stays scarce.
   [[2]](https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies#fn-MGxd8omwNShoqperA-2)
2. Cheap foreign capital. The bloc's projects would pay much higher returns that could not be matched by country lacking the technology. Foreign savers may thus be forced to accept a minority of the full returns. Third countries save about 6.6 trillion dollars a year, and I would guess a tenth to a third of it could be drawn in, providing roughly half a trillion to two trillion dollars a year.

Both effects allow the bloc to import machinery and materials, totalling perhaps one to three trillion dollars' worth 9f such goods a year a year. In my model, with the goods arriving in the mix that third countries produce:

| Goods brought in (trillion 2025 USD/yr) | Goods arrive every year: US and allies' relative to no imports | Goods arrive every year: US and allies relative to China | Goods arrive for three years: US and allies' relative to no imports | Goods arrive for three years: US and allies relative to China |
| --- | --- | --- | --- | --- |
| 0 | 1.00 | 0.72 | 1.00 | 0.72 |
| 1 | 1.13 | 0.81 | 1.07 | 0.77 |
| 2 | 1.25 | 0.90 | 1.14 | 0.82 |
| 3 | 1.37 | 0.98 | 1.20 | 0.87 |

Of course, China would also be bidding for the same goods, although it would probably be at a disadvantage given its technological lag and its weaker protections for foreign investors. This somewhat narrows the advantage the US and its allies gain from trade.

If the US instead acts alone, the same two advantages apply to its allies, and there they are larger. The allies have about 170 million jobs that can be done remotely, paying about 8 trillion dollars a year, and they save about 10 trillion dollars a year. I would guess the US could then bring in three to five trillion dollars of goods a year, most of it from its allies:

| Goods brought in (trillion 2025 USD/yr) | Goods arrive every year: US's relative to no imports | Goods arrive every year: US relative to China | Goods arrive for three years: US's relative to no imports | Goods arrive for three years: US relative to China |
| --- | --- | --- | --- | --- |
| 0 | 1.00 | 0.21 | 1.00 | 0.21 |
| 3 | 1.99 | 0.43 | 1.52 | 0.33 |
| 5 | 2.44 | 0.52 | 1.71 | 0.37 |

China would remain larger than the US, and many of the goods would come out of what the allies could otherwise invest themselves.

These estimates assume that trade stays stable. How third countries respond is partly captured by the range of goods brought in, since harder bargaining or export restrictions mean a lower row of the tables. But financial shocks and geopolitical tensions could cause more severe disruptions to trade, in particular to trade between the US and China. I would expect this to cause delays rather than lasting losses, since third countries can supply many of the goods the US and China now sell each other. It is unclear which side such delays would favor.

## Putting it together

Each economy's size relative to China when all reinvest equally, and the years until China passes the US and its allies if it reinvests 90% of its new output and they reinvest 50%:

| Case | US relative to China | US and allies relative to China | Years until China passes the US and allies |
| --- | --- | --- | --- |
| Baseline | 0.21 | 0.72 | 3.6 |
| One-year technology lag |  |  |  |
| China builds ahead | 0.25 | 0.85 | 3.8 |
| China does not build ahead | 0.43 | 1.44 | 4.8 |
| Trade |  |  |  |
| Low | 0.33 | 0.77 | 3.6 |
| High | 0.52 | 0.98 | 3.7 |
| Combined |  |  |  |
| China builds ahead, low trade | 0.38 | 0.91 | 3.9 |
| China does not build ahead, high trade | 1.04 | 1.97 | 5.0 |

In the low trade case, I assume the US and its allies bring in 1 trillion dollars of goods a year from other countries, and that the US alone brings in 3 trillion from both its allies and other countries, in each case for three years. In the high trade case, these are 3 trillion and 5 trillion, arriving every year. Both assume trade continues freely.

As we can see, the US alone is substantially smaller than China unless one makes very optimistic assumptions about Chinese lags and trade, while the US and its allies combined are comparable in size to China. However, if China has a significantly higher long-run saving rate than the US and its allies, any initial production advantage in the West is only temporary, with China overtaking the West within three and a half to five years.

## Appendix: data and sensitivity

The input-output framework I use to study post-AGI economic growth is explained in [Part 1](https://www.lesswrong.com/posts/rpqGWRoRWvqJ4Hqgn/the-ai-industrial-explosion-part-1-maximum-growth-rates-with) and [Part 2](https://www.lesswrong.com/posts/HHrwDFhwZFmACeBRS/the-ai-industrial-explosion-part-2-transition-dynamics) of the AI Industrial Explosion series. Each economy is described by an input-output table, which records what each industry produces, what it buys from every other industry, and how much of each good goes to consumption, investment, and trade. I put every economy on a common classification of 145 goods, value its output at US prices, and bring it forward to 2026. The baseline uses these sources:

* US: the [Bureau of Economic Analysis](https://www.bea.gov/industry/input-output-accounts-data)'s 2017 benchmark table, which has 401 industries, moved to 2026 with its estimates of real output by industry.
* China: the National Bureau of Statistics' 2020 table, which has 153 sectors, moved to 2026 with official output statistics. It is recorded in yuan. I convert it to US prices sector by sector, using physical quantities where the two countries publish comparable ones, such as steel, vehicles, and construction, and elsewhere the relative price levels in the Groningen [Productivity Level Database](https://www.rug.nl/ggdc/productivity/pld/).
* Allies: the OECD's [Inter-Country Input-Output tables](https://www.oecd.org/en/data/datasets/inter-country-input-output-tables.html) for 2017, which have 45 sectors, moved to 2026 with each country's real output growth by industry and converted to US prices with the same price-level database.

The autonomous sector uses the US table's production methods in every economy.

I ran several sensitivity checks on this data:

| Data | US's relative to China | US and allies' relative to China |
| --- | --- | --- |
| Baseline | 0.21 | 0.72 |
| Low conversion of China's output | 0.24 | 0.79 |
| High conversion of China's output | 0.16 | 0.55 |
| OECD tables alone, 45 sectors | 0.23 | 0.76 |
| Baseline data at 45 sectors | 0.24 | 0.74 |
| EXIOBASE alone, 71 product groups | 0.26 | 0.72 |
| China's production methods | 0.44 | 1.36 |

The low and high conversion rows use the lowest and highest estimates of China's price level when converting its output from yuan to US prices. The OECD and [EXIOBASE](https://www.exiobase.eu/) rows constructs every economy solely from that single source, using the OECD's 45 sectors and with EXIOBASE's 200 products grouped into 71. The baseline at 45 sectors is for comparison with the OECD row. The last row uses China's production methods for the autonomous sector in every economy. The autonomous sector then grows at 0.37 a year against 0.65. Since these methods are slower, new capital would instead be built with methods close to those of the US, or with the faster ones I discuss in [Part 3](https://www.lesswrong.com/posts/drvdPzHysdiDEpoQE/the-ai-industrial-explosion-part-3-going-faster).

These calculations hold each economy's trade at today's levels. The US runs a trade deficit equal to 15% of its investment, the US and its allies together a deficit of 4%, and China a trade surplus of 13%. Naively, with balanced trade the US would have 15% less to invest and China 13% more, which would lower the US's size relative to China by about a quarter, and that of the US and its allies by about 15%. It is difficult to incorporate this properly, however, because the results depend on how trade changes and what substitutes are available.

1. GDP and investment at market exchange rates are the IMF's forecasts for 2026 from its April 2025 World Economic Outlook. Price-adjusted GDP is the IMF's figure at purchasing power parity, which corrects for differences in prices between countries and is the closest match to the first table. Price-adjusted investment is from my model's starting data for 2026, valued at US prices, and there China is the mainland alone. Equipment output is metals, machinery, electronics, and vehicles, from the OECD's 2020 figures moved to 2026 with each country's manufacturing growth. [↩︎](https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies#fnref-MGxd8omwNShoqperA-1)
2. The share of jobs that can be done remotely in each broad occupation group is fitted to the country estimates of [Dingel and Neiman (2020)](https://www.nber.org/papers/w26948) and applied to the International Labour Organization's estimates of each country's employment by occupation, with pay from its earnings data (official wage statistics for China). The lower figure has digital workers sold at one price to every buyer, and the higher has a separate price for each country. At FLOP/s per worker, compute stops being scarce after about two and a half years. [↩︎](https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies#fnref-MGxd8omwNShoqperA-2)

  
  
[Discuss](https://www.lesswrong.com/posts/vvxX6XXf8wsmAyMDC/given-agi-china-could-probably-outgrow-the-us-and-allies#comments)
