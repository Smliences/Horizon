---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 29 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang：一种在 GPU 上解析 JSON 的算法](#item-tech-news-2) ⭐️ 8.0/10
3. [拉高门槛、锁定未来：AI 集中控制引发研究机会担忧](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达 AI 芯片占全球 EUV 产能 6–9%，较 2023 年 1% 大幅上升](#item-tech-news-4) ⭐️ 8.0/10
5. [Armin Ronacher 年度回顾：智能体工程与开源社区的未来](#item-tech-news-5) ⭐️ 8.0/10
6. [SK 海力士提前量产八层 32 GB HBM4E](#item-tech-news-6) ⭐️ 8.0/10
7. [特朗普拒绝签署芯片出口管制法案，法案仍将于 1 月 1 日自动生效](#item-tech-news-7) ⭐️ 8.0/10
8. [日本放宽无驾驶座自动驾驶车标准，12 月 27 日起免装方向盘](#item-tech-news-8) ⭐️ 8.0/10
9. [第 40 届混沌通信大会：Hacker News 讨论精选演讲与直播](#item-tech-news-9) ⭐️ 7.0/10
10. [Tinyapps.org：收录小于 1.44MB 的 Windows 与 Mac 软件目录](#item-tech-news-10) ⭐️ 7.0/10
11. [新碰撞攻击降低 38 步 SHA-512 成本，全算法未破](#item-tech-news-11) ⭐️ 7.0/10
12. [Alex Chan 用静态站点生成器发布 Git 仓库](#item-tech-news-12) ⭐️ 7.0/10
13. [Antigravity 开放云端部署，用户可直接发布应用](#item-tech-news-13) ⭐️ 7.0/10
14. [智元机器人将于 12 月 29 日首发超拟人机器人 NORA](#item-tech-news-14) ⭐️ 7.0/10
15. [Google DeepMind 为 Gemini Carbon 和 Neon 部署密码分析防护](#item-tech-news-15) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 声称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。证明材料已发布在 GitHub 上，距其 12 月 19 日提出较弱形式的证明仅隔 6 天。两份证明仍需独立审查和验证；该模型在过程中提出两个新数学理论，其中一个横跨 4 篇配套长文，伦敦数学教授 Abhishek Saha 称这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是克雷数学研究所七大千禧年大奖难题之一，涉及椭圆曲线有理点群结构与 L 函数解析性质之间的关系。OpenAI 此前于 12 月 19 日提出了该猜想的较弱形式证明，此次更强形式的证明在仅 6 天后发布。

**「影响」** 若经独立验证属实，这将是 AI 辅助数学研究的重要突破：AI 不仅提出了新数学理论，还可能显示出递归自我改进的迹象。不过目前证明仍需审查，不能据此确认结果成立。

**标签**: `#人工智能`, `#数学研究`, `#千禧年难题`, `#形式化证明`, `#递归自我改进`

---

<a id="item-tech-news-2"></a>
### [JSON Huang：一种在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

作者 Matthew 发布了一篇技术文章，介绍一种利用 GPU 加速解析 JSON 的算法，并开源了名为 \`pleasant\` 的解析器实现（https://github.com/friendlymatthew/pleasant）。文章重点讲解了如何用并行前缀和（parallel prefix-sum）技术处理 JSON 状态机，并计划与 simdjson 在吞吐量和能效上进行对比。社区讨论指出该算法对小型文档可能因数据传输开销而收益有限，更适合大型文件和批处理场景，同时有评论提到 AutomataLab 的 cuJSON 已在 ASPLOS '26 发表并支持 GPU 解析。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景知识」** JSON（JavaScript Object Notation）是一种基于文本的轻量级数据交换格式，使用名称-值对数组和对象来存储和传输数据，因其人类可读且易于机器解析而被广泛采用。GPU 加速解析通常依赖并行前缀和（prefix sum）等技术来高效处理大规模数据，而 simdjson 是目前 CPU 端广泛使用的高性能 JSON 解析器，常作为 GPU 方案的性能基准。

**「实际影响」** 对于需要在 GPU 上批量处理大型 JSON 文件的用户（如数据分析、OLAP 场景），该算法和 \`pleasant\` 实现提供了一种将解析工作留在 GPU 端的可行路径；但评论者提醒，若未将主机到设备的数据传输时间纳入测量，小型文档的 GPU 方案可能无法体现优势。此外，AutomataLab 的 cuJSON 已在 ASPLOS '26 发表并提供 Python 包（cuJSON-rs，MIT 许可），支持 NVIDIA GPU 上的 JSON 和 JSON Lines 解析，为该领域提供了已有的替代方案。

**「社区讨论」** 评论者 ashvardanian 分享了在 UStore DBMS 引擎中使用 StringZilla v6 的 GPU 后端（NVIDIA、AMD、Apple）来桥接 OLTP 与 OLAP 场景的实际经验；resarytrew 则指出小型文档上 GPU 不太可能带来收益，关键在于大型文件和批处理的阈值，且需将数据传输开销纳入测量才有意义。yangrq 提问该工作是否重复了 AutomataLab 已发表的 cuJSON（ASPLOS 论文），暗示该领域已有先行研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/JSON">JSON - Wikipedia</a></li>
<li><a href="https://www.json.org/json-en.html">JSON</a></li>
<li><a href="https://www.w3schools.com/whatis/whatis_json.asp">What is JSON - W3Schools</a></li>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>
<li><a href="https://packages.ecosyste.ms/registries/pypi.org/packages/cujson">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-3"></a>
### [拉高门槛、锁定未来：AI 集中控制引发研究机会担忧](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 8.0/10

Josh Strange 于 2026 年 12 月 27 日在其博客发表文章《Pulling up the ladder, locking down the future》，批评 AI 能力日益集中于少数机构、访问权受到限制，并认为这种趋势可能压缩普通研究者和独立开发者的机会。文章属于观点性评论而非技术发布或实验结果；作者还提到，他删减了关于前沿模型应进入公共领域的部分，可能另写专文展开。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 该文讨论的是 AI 访问权、企业集中控制和开放研究等技术与政策议题。Hacker News 评论引用了数学家陶哲轩使用开放模型提问数学的截图，作为普通研究者仍能借助开放模型开展工作的例证；但这一引用属于社区讨论，不能证明相关模型的具体能力或政策变化。

**「影响」** 对依赖开放模型、独立部署或多供应商切换的研究者和开发者而言，文章提出的实际风险是：访问政策、许可限制或供应商规则变化可能使既有工作流中断。评论者 skybrian 建议把可切换性作为降低依赖的手段，例如准备替代模型；这是个人策略建议，并非已证实的合规或技术结论。

**「社区讨论」** 讨论主要围绕“平等”与“独立”的目标展开：skybrian 认为追求与大型 AI 实验室竞争并不现实，减少依赖并准备切换模型更可行；black\_rabbit\_ 和 brushfoot 则引用作者关于“不犯罪的社会会停滞”的观点，强调改变不公正法律有时需要挑战现行规则。作者 joshstrange 回应称欢迎进一步讨论，并表示原本删减的公共领域部分可能单独成文。

**标签**: `#artificial intelligence`, `#technology policy`, `#open source`, `#corporate concentration`, `#software engineering`

---

<a id="item-tech-news-4"></a>
### [英伟达 AI 芯片占全球 EUV 产能 6–9%，较 2023 年 1% 大幅上升](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

据 Epoch AI 数据分析，英伟达 AI 芯片目前占全球 EUV 光刻产能的 6–9%，而 2023 年这一比例仅为 1%。这一增长反映了 AI 硬件需求正将先进半导体制造产能高度集中化。社区讨论还指出，约 50% 的 EUV 产能用于高带宽内存（HBM）制造，而 HBM 几乎仅被 AI 数据中心使用，普通消费者难以获得。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是半导体制造中使用 13.5 纳米极紫外光在芯片晶圆上刻画精细图案的关键技术，目前全球仅有荷兰 ASML 一家公司能够生产 EUV 光刻机。ASML 在 2026 年第二季度实现 93 亿欧元销售额和 29 亿欧元净利润，预计 2026 年全年营收为 430–450 亿欧元，并计划 2027 年将 EUV 产能再提升 30%。

**「影响」** 英伟达对 EUV 产能份额的快速攀升意味着先进制程芯片制造正日益向少数 AI 芯片厂商集中，供应链集中度风险上升。对于依赖先进制程芯片的开发者与组织而言，这可能意味着获取尖端制造产能的门槛和成本将越来越受少数厂商的产能分配策略影响，而非单纯的市场竞争决定。

**「社区讨论」** 多位讨论者关注了 EUV 产能高度集中于单一供应商（ASML）所带来的脆弱性，认为这是一个可被利用的瓶颈点。另一位用户指出，约 50% 的 EUV 产能已用于 HBM 制造，而 HBM 几乎仅服务 AI 数据中心，这使得传统上依赖商品化硬件进行创新的初创企业面临更加不对称的竞争环境。这些观点反映了社区对供应链集中风险的担忧，但属于个人分析而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.publish0x.com/cryptocurrencies-and-stocks-articles/asml-one-of-the-most-critical-companies-in-the-ai-race-xjyvlvm">ASML : One of the Most Critical Companies in the AI Race</a></li>
<li><a href="https://singularity.kiwi/asml-q2-2026-raises-forecast-euv-capacity-2026/">ASML Just Raised Its 2026 Forecast to €45 Billion... | Singularity.Kiwi</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#supply chain`, `#data centers`

---

<a id="item-tech-news-5"></a>
### [Armin Ronacher 年度回顾：智能体工程与开源社区的未来](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 8.0/10

Armin Ronacher 发布年度回顾，分析智能体工程（agentic engineering）的现状与未来走向。Simon Willison 转载并附评论，指出许多退出这场技术变革的老同事恰恰是最需要参与引导变革的人。Ronacher 认为，无论 Python、Rust 还是 JavaScript 社区都将受到冲击：LLM 在开放信息上训练，但先行企业正在关闭大门。他同时强调，变革中也有与开源价值观一致的部分，因此社区不应完全退出讨论。

rss · Simon Willison · 12月27日 11:54

**「背景」** 智能体工程指利用 LLM 驱动的编码智能体（coding agents）参与软件开发的新实践。开源与自由软件社区长期为自由软件和宽松许可证而战并取得胜利，如今面临 LLM 在开放信息上训练、但商业公司逐步封闭生态的新环境。Ronacher 是 Flask 和 Jinja 等项目的创建者，长期活跃于 Python 开源社区。

**「影响」** Ronacher 警告，智能体技术将对开源社区产生痛苦冲击，可能带来劳动力市场的全面重构。他呼吁目前退出讨论的人重新参与，因为社区的声音和经验对引导变革方向至关重要。Willison 对此表示认同，认为这些退出者的视角恰恰是最需要的。

**标签**: `#agentic-engineering`, `#open-source`, `#software-engineering`, `#AI`, `#community`

---

<a id="item-tech-news-6"></a>
### [SK 海力士提前量产八层 32 GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”开发，并比原计划提前启动量产，先行投产八层 32 GB 版本。该产品由 8 颗 32 Gb DRAM 裸片垂直堆叠，采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。彭博社称，此举正值与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「技术背景与此前进展」** HBM（高带宽内存）是通过多层 DRAM 裸片垂直堆叠并以先进封装连接的高性能 AI 存储器，SK 海力士此前已于 6 月开始向客户送样 12 层 48 GB 版本 HBM4E。彭博社报道指出，SK 海力士此次提前量产 HBM4E，正值其与三星电子在 AI 加速器存储器供应上的竞争加剧。

**「对 AI 内存竞争的影响」** 提前量产使 SK 海力士在下一代 AI 内存供应上先于三星电子取得先发优势，可能影响 AI 加速器厂商的供应商选择。行业分析指出，随着各客户定制 AI 芯片的竞争加剧，下一代 AI 内存市场的争夺预计将更加激烈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry">SK Hynix Starts Mass Output of HBM 4 E Early Amid... - Bloomberg</a></li>
<li><a href="https://www.straitstimes.com/business/sk-hynix-starts-hbm4e-chip-production-as-samsung-rivalry-intensifies">SK Hynix starts HBM 4 E chip production | The Straits Times</a></li>
<li>SK Hynix Begins Mass Production of HBM4E, Intensifying AI Memory Competition</li>

</ul>
</details>

**标签**: `#AI hardware`, `#HBM memory`, `#semiconductors`, `#SK Hynix`, `#data-center infrastructure`

---

<a id="item-tech-news-7"></a>
### [特朗普拒绝签署芯片出口管制法案，法案仍将于 1 月 1 日自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

特朗普拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但表示不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。新法案将芯片出口管制从行政规章升级为联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并要求受管制芯片配备位置验证等追踪机制。法案还封堵远程算力租赁路径，要求商务部在 60 天内出台最终规则，对受关注国家实体远程访问美制受管制 AI 芯片实施许可证管理。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依赖商务部的行政规则，总统或行政部门拥有较大的自由裁量权，可单方面调整管制力度。新法案将具体的芯片性能门槛（如总处理性能 TPP、DRAM 带宽等指标）直接写入法律，意味着未来若要放松管制必须经过国会修法，行政部门难以单方面放行。

**「影响」** 该法案对 AI 硬件供应链、半导体制造和云计算行业产生直接影响。晶圆代工厂被要求逐笔申请许可，同型号受控芯片对华及澳门的累计出货量不得超过其在美国境内交付量的 50%。韩国三星电子和 SK 海力士在华运营的存储芯片工厂获得新规豁免，但仍需每年申请特定设备许可。欧盟委员会及荷兰政府对该法案中的域外管辖条款表示遗憾和反对。

**标签**: `#AI chips`, `#export controls`, `#semiconductor supply chain`, `#U.S.-China technology policy`, `#cloud computing`

---

<a id="item-tech-news-8"></a>
### [日本放宽无驾驶座自动驾驶车标准，12 月 27 日起免装方向盘](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 8.0/10

日本国土交通省于 12 月 25 日宣布修订车辆安全标准，自 12 月 27 日起对不设驾驶座的自动驾驶车免除方向盘、踏板和后视镜等要求，但豁免仅限手动驾驶速度不超过每小时 6 公里的车辆。碰撞乘员保护标准的豁免仅适用于无驾驶座货车，乘用车和巴士仍须达标。修订还引入联合国 3 级、4 级自动驾驶国际标准，要求安全性不低于具备能力且谨慎的人类驾驶员；新型车自 2027 年 1 月 30 日起适用，继续生产车型自 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「背景」** 此次修订依据的是 6 月在联合国世界车辆法规协调论坛（WP.29）上达成的无手动控制装置车辆安全规则。WP.29 是负责制定全球车辆技术法规的国际机构，其相关标准为各国修订本国法规提供了框架基础。

**「影响」** 该修订为日本低速无人驾驶车辆的设计和运营提供了明确的法规路径，使制造商无需为不设驾驶座的低速车辆安装方向盘等传统控制装置。但 6 公里/小时的速度上限和碰撞保护豁免仅适用于无驾驶座货车的限制，意味着乘用车和巴士制造商仍需满足完整的碰撞安全标准，适用范围有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.driverless.news/article/japan-mlit-steering-wheel-free-certification">Japan Moves to Certify Driverless Cars Without Steering Wheels or...</a></li>

</ul>
</details>

**标签**: `#autonomous vehicles`, `#AI regulation`, `#robotics`, `#transportation systems`, `#policy`

---

<a id="item-tech-news-9"></a>
### [第 40 届混沌通信大会：Hacker News 讨论精选演讲与直播](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 7.0/10

Hacker News 用户围绕第 40 届混沌通信大会（40th Chaos Communication Congress）的演讲与直播展开讨论，重点关注路由、模糊测试和 Lean 形式化验证等议题。直播可通过 streaming.media.ccc.de/40c3/ 直接访问，但部分用户认为今年值得关注的演讲选择有所减少。

hackernews · sebastian\_z · 12月27日 15:05 · [社区讨论](https://news.ycombinator.com/item?id=51074580)

**「背景信息」** 混沌通信大会是面向软件工程、安全研究、系统和开源社区的重要年度活动，通常提供演讲日程和线上直播。第 40 届大会的相关页面列出了活动与直播入口。

**「社区讨论」** 有用户希望 NewPipie 改进 CCC 视频的发现体验，因为当前只能按随机顺序列出全部活动；另有用户表示今年值得关注的演讲选择逐年减少，并期待“Routing ohne CPU”“Fuzzing is not dead”和“Formal verification in Lean”等演讲。

**标签**: `#Chaos Communication Congress`, `#security research`, `#formal verification`, `#fuzzing`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Tinyapps.org：收录小于 1.44MB 的 Windows 与 Mac 软件目录](https://tinyapps.org/) ⭐️ 7.0/10

Tinyapps.org 是一个收录小于 1.44MB 的 Windows 和 Mac 软件的目录网站。1.44MB 这一限制对应 3.5 英寸双面高密度软盘的历史容量，评论中提及了 Anim8or 0.98 版约 1.19MB 的 3D 动画软件，以及一个仍在开发中的小于 1MB 的原生应用框架 milktea。该目录主要是一个精选资源集合，而非重大技术突破。

hackernews · \_mpn\_ · 12月27日 13:45 · [社区讨论](https://news.ycombinator.com/item?id=51073734)

**「背景说明」** 1.44MB 是 3.5 英寸双面高密度软盘的存储容量，这一限制反映了早期软件分发时代的硬件约束。评论中提到，1990 年代中期通过 28.8Kbps 调制解调器下载软件时，多数应用体积在 2MB 以下，软盘容量成为软件大小的实际限制因素。

**「社区讨论」** 用户 LanceJones 回忆 1996-97 年运营 Windows 95 共享软件通讯时，因使用 28.8Kbps 调制解调器，多数应用小于 2MB，订阅达 12 万后被 CNET 收购。用户 ricardobeat 分享了其正在开发的开源项目 milktea，旨在让小于 1MB 的原生应用再次变得容易开发，目前主要是一个 TUI 框架，也可构建为小于 2MB 的桌面或移动应用，仍处于开发阶段。

**标签**: `#software engineering`, `#minimalism`, `#open source`, `#computer systems`, `#technology history`

---

<a id="item-tech-news-11"></a>
### [新碰撞攻击降低 38 步 SHA-512 成本，全算法未破](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一项新的密码分析研究报告了针对 38 步 SHA-512 的实用碰撞攻击，将碰撞成本从 2^99 降至 2^53.58（约 1,479 块 V100 GPU 小时），但 SHA-512 完整算法共 80 步，该攻击并未突破完整算法。论文还指出相关方法可应用于 38 至 39 步的 SHA-256。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 SHA-2 家族中的哈希函数，共 80 步（round），广泛用于数字签名、证书和区块链等安全场景。此前针对 SHA-512 的碰撞攻击仅能处理约 28 步（2024 年水平），而完整算法至今未被攻破。

**「影响」** 对于安全工程师而言，该结果意味着在依赖 SHA-512 时仍需关注安全裕度，但目前无需紧急迁移。社区讨论指出，从 38 步到 39 步的工作量跃升约 2^39.4 倍（约 7500 亿倍），表明攻击在接近 39 步时遭遇陡峭壁垒，短期内不构成对完整 SHA-512 的实际威胁。

**「社区讨论」** 多位评论者强调该攻击仅针对严重削弱的 SHA-512 版本，并非完整算法被破。有评论指出过去两年进展显著（28 步→38 步），并认为 AI 正在加速密码分析进步，建议采用更大安全参数的方案。另一位评论者则指出已知攻击已覆盖 57 步，而 SHA-512 为 80 步，这些攻击远非实用。

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#security engineering`, `#AI-assisted cryptanalysis`

---

<a id="item-tech-news-12"></a>
### [Alex Chan 用静态站点生成器发布 Git 仓库](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 7.0/10

Alex Chan 将自己的公开项目从 GitHub 迁移到自建静态托管，利用 Git 的 dumb protocol 通过 HTTP 提供只读仓库副本。该方案依赖静态文件服务，无需运行 Git 服务端进程。Simon Willison 转述并推荐了这篇技术文章。

rss · Simon Willison · 12月27日 12:25

**「背景概念」** Git dumb protocol 是 Git 传输协议的一种，允许通过普通 HTTP 静态文件直接提供仓库的只读访问，无需 Git 服务端运行 smart protocol 处理逻辑。Git 官方文档将其列为 Git 内部传输协议之一。

**「影响与适用场景」** 对于希望摆脱 GitHub 托管、拥有静态文件托管能力的开发者，该方案提供了一种可行的自建 Git 仓库发布路径。读者需注意 dumb protocol 仅支持只读访问，不适合需要推送或写权限的协作场景。

**标签**: `#git`, `#static-site-generators`, `#open-source`, `#web-hosting`, `#developer-tools`

---

<a id="item-tech-news-13"></a>
### [Antigravity 开放云端部署，用户可直接发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 的 Varun Mohan 宣布，所有 Antigravity 用户现在可以直接从 Google Cloud 远程代理部署应用，无需本地配置云工具。符合条件的 Google AI Pro 或 Ultra 个人账号可免绑信用卡使用，最多免费部署 10 个线上应用。用户在对话中描述应用后，系统会自动配置 Cloud Run、Firestore 和 Google 登录，并生成可分享的 HTTPS 链接。

telegram · zaihuapd · 12月27日 03:00

**「背景」** Antigravity 是 Google DeepMind 推出的 AI 编程工具，此前用户需要自行配置云环境才能将应用部署上线。此次更新将部署流程内置于对话式开发体验中，降低了应用发布的操作门槛。

**「影响」** 对于软件工程和 AI 应用开发者而言，这一能力意味着无需掌握 Cloud Run、Firestore 等 Google Cloud 服务的配置细节即可完成从开发到上线的全流程。符合条件的个人账号用户可在不绑定信用卡的情况下快速验证和分享应用，但免费额度上限为 10 个线上应用，超出后可能需要付费方案。

**标签**: `#Google Antigravity`, `#云端部署`, `#AI应用开发`, `#Google Cloud`, `#开发者工具`

---

<a id="item-tech-news-14"></a>
### [智元机器人将于 12 月 29 日首发超拟人机器人 NORA](https://www.bilibili.com/video/BV1jr2jzGE1B/) ⭐️ 7.0/10

智元机器人（AGIBOT）宣布将于 12 月 29 日 14:30 全球首发超拟人高阶智能机器人 NORA，官方将其定位为“全球首个具身偶像”。发布会将在智元 AGIBOT 视频号、B 站和小红书同步直播。目前该消息仅为官方预告，NORA 的硬件参数、交互能力、售价及商业化计划等细节尚未公布，也缺乏独立验证。

telegram · zaihuapd · 12月27日 12:18

**「背景」** 智元机器人由稚晖君（彭志辉）创立，是国内人形机器人领域的重要企业之一。此次 NORA 的发布延续了智元在具身智能与人形机器人方向的产品布局，官方以“具身偶像”这一概念强调其高度拟人化的交互定位。

<details><summary>参考链接</summary>
<ul>
<li>智元机器人 12 月 29 日首发超拟人智能机器人 NORA，号称“全球首个具身偶像”_新浪科技_新浪网</li>
<li>机器人也要出道了！智元首发超拟人NORA：号称全球首个具身偶像_互动_产品_台灵犀</li>
<li>智元机器人 12 月 29 日首发超拟人智能机器人 NORA，号称“全球首个具身偶像” - IT之家</li>

</ul>
</details>

**标签**: `#embodied AI`, `#humanoid robotics`, `#product launch`, `#artificial intelligence`, `#technology industry`

---

<a id="item-tech-news-15"></a>
### [Google DeepMind 为 Gemini Carbon 和 Neon 部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 已开始为最新 Gemini 模型 Carbon 和 Neon 部署密码分析防护，并更新生成式 AI 禁止使用政策，禁止用模型削弱广泛使用的加密方案。DeepMind 预计防护只影响极少数特定请求：开发者仍可用 Gemini 把代码迁移到后量子加密、做安全审查，教学与数学证明生成照常。公司承认防护可能误拒，正改进以减少误报。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 此前美国机构于 12 月 2 日呼吁加快向后量子加密迁移，这一政策背景促使 DeepMind 在部署密码分析防护时明确允许后量子迁移等正当用途，同时限制可能削弱现有加密的请求。

**「对开发者的影响」** 开发者使用 Gemini Carbon 和 Neon 进行后量子加密迁移、安全审查、教学和数学证明生成等正当用途不受影响，但可能遇到误拒。DeepMind 表示正在持续改进防护以减少误报（tool-3-1, tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li>Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</li>
<li>Google adding &#x27;cryptanalysis safeguards&#x27; to Gemini Neon ...</li>

</ul>
</details>

**标签**: `#AI safety`, `#cryptography`, `#Gemini`, `#security policy`, `#post-quantum encryption`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币（约合 1.12 万亿美元），其中电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局称，人工智能相关设备的持续需求带动了工业利润增长；11 月当月工业企业利润同比增长 4.9%。

**标签**: `#China industrial profits`, `#electronic equipment`, `#artificial intelligence`, `#economic data`, `#official statistics`

---
{% endraw %}
