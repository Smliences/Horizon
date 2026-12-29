---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 21 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量漏洞修复与后量子密码迁移](#item-tech-news-1) ⭐️ 9.0/10
2. [Ansible Galaxy 官方仓库遭重大入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [Morris 蠕虫原始源代码在 38 年后被恢复](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepSeek 工程师的内部视角与开源模型生态讨论](#item-tech-news-4) ⭐️ 8.0/10
5. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-6) ⭐️ 8.0/10
7. [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型尚未合入](#item-tech-news-7) ⭐️ 8.0/10
8. [OpenAI 称 Codex Cloud 可在 iPhone 上直接构建并预览 iOS 应用](#item-tech-news-8) ⭐️ 8.0/10
9. [Three.js 黏土动画工具开源](#item-tech-news-9) ⭐️ 7.0/10
10. [用户信任转向：Claude 桌面端安全争议与 LLM 市场低切换成本](#item-tech-news-10) ⭐️ 7.0/10
11. [Linux man-pages 因资金不足停止维护](#item-tech-news-11) ⭐️ 7.0/10
12. [Claude Desktop 隐藏设备检查工具曝光](#item-tech-news-12) ⭐️ 7.0/10
13. [中国发现针对 AI 开发环境的木马病毒，窃取凭据并盗用算力挖矿](#item-tech-news-13) ⭐️ 7.0/10
14. [中国首部人工智能法草案提请人大常委会初次审议](#item-tech-news-14) ⭐️ 7.0/10
15. [美国国防部将长鑫存储移出 1260H 中国军事企业名单](#item-tech-news-15) ⭐️ 7.0/10
16. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-16) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](#item-tech-blog-1) ⭐️ 9.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [从 AI 押注到石油冲击：2026 年市场六大主题回顾](#item-finance-news-1) ⭐️ 9.0/10
2. [特朗普称美联储是美国“最危险的敌人”，要求降息](#item-finance-news-2) ⭐️ 8.0/10
3. [工行、农行、建行计划 2027 年网络安全预算增长约 10%至 15%](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量漏洞修复与后量子密码迁移](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已于 2026 年 12 月 28 日发布，这是 OpenSSH 项目对经典密码学不确定性的首次回应，重点关注有限域密码学和 256 位素数域椭圆曲线密码学。该版本在 2.5 个月内提交的变更量超过 2025 年全年，包含大量漏洞修复，其中部分具有安全影响。同时，该版本移除了压缩功能，并发布了两个内容相同的 tarball（分别标记为 V\_10\_7\_P1 和 V\_10\_7\_P2，指向同一提交）。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学（PQC）指开发目前被认为（但尚未被证明）能够抵抗量子计算机攻击的新型密码算法，通常为公钥算法。OpenSSH 10.6 已于此前发布，而 10.7 版本正是在此基础上对经典密码学（尤其是有限域和椭圆曲线密码学）日益增长的不确定性做出的初步回应。

**「影响」** OpenSSH 10.7 的发布频率加快，与近期 AI 驱动的安全漏洞报告激增直接相关，预计短期内将保持更频繁的发布节奏。管理员在升级前应仔细审查该版本的安全加固变更，因为大量漏洞修复中部分具有安全影响，且压缩功能的移除可能影响依赖该功能的现有部署。

**「社区讨论」** 社区成员对压缩功能的移除表示欢迎，认为这长期违反了关注点分离原则，且后来被证明存在密码学隐患。关于 ECDSA 随机数重用问题，有评论指出 Linux 已修复了大部分与启动时 urandom 初始化相关的缺陷，但仍需关注如确保虚拟机使用 virtio-rng 等运维细节。此外，有用户询问是否存在仅支持现代加密和认证协议、无需向后兼容的精简版 OpenSSH，以便在小规模部署和 Tailscale 场景中最小化攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#software engineering`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy 官方仓库遭到入侵，可能存在恶意自动化集合（collections），攻击自 12 月 7 日开始。官方建议自该日起直接或通过镜像/缓存下载过 collections 的组织立即进行完整性校验并采取补救措施。geerlingguy 于 12 月 28 日在 Hacker News 上发布了相关分析，引发了广泛讨论。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态中用于分发角色（roles）和集合（collections）的官方包仓库，开发者通常通过 \`ansible-galaxy install\` 命令直接从该仓库拉取自动化组件。由于 Ansible 在基础设施自动化领域被广泛采用，Galaxy 仓库的完整性直接关系到大量生产环境的安全。

**「影响与建议」** 自 12 月 7 日起通过任何渠道（包括镜像和缓存）下载 Ansible collections 的用户应立即核查已安装集合的来源、版本和安装时间，并对可疑集合进行完整性验证。社区成员 andreashaerter 在 Ansible 论坛发布了如何列出已安装 collections 及其来源与日期的具体方法，供用户参考执行排查。

**「社区讨论」** 社区讨论主要围绕供应链安全的紧迫性展开。frostbyte64 指出包管理器仓库目前面临最高风险；devsda 分享了自己因此次事件决定在新年假期期间将暴露面缩减至最低并启用 VPN 的计划；andreashaerter 则因原 Hacker News 评论被删除而在 Ansible 论坛重新发布了排查指南。这些观点反映了从业者对供应链攻击的实际担忧和应对行动。

**标签**: `#supply-chain security`, `#Ansible`, `#open source`, `#infrastructure automation`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Morris 蠕虫原始源代码在 38 年后被恢复](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

一篇调查博客详细记录了 Morris 蠕虫原始源代码在 38 年后被恢复的过程。该蠕虫于 1988 年 11 月 2 日感染了运行 4.2 和 4.3 Berkeley UNIX 的 VAX 计算机和 SUN-3 工作站。博客作者通过分析编译代码中 XOR 函数的前 10 个字节，成功恢复了六个新的二进制文件。源代码现已在 archive.org 上公开发布。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** Morris 蠕虫是 1988 年 11 月 2 日释放的一种自我复制程序，影响了运行 4.2 和 4.3 Berkeley UNIX 的 VAX 计算机和 SUN-3 工作站。该事件导致其作者 Robert T. Morris 被康奈尔大学开除，并成为首位依据反黑客法规被定罪的人。此前，研究人员从未见过该蠕虫的原始源代码，所有报告均不完整或存在错误。

**「影响」** 源代码的恢复使研究人员首次能够直接检查 Morris 蠕虫的完整实现，而非依赖不完整的报告或逆向工程。此前所有关于该蠕虫的分析均基于不完整或错误的信息，此次恢复为网络安全历史研究提供了原始的一手资料。

**「社区讨论」** Hacker News 用户指出博客作者联系了 30 多名参与蠕虫分析的人员，但未提及是否联系了蠕虫作者 Robert Morris。此外，有用户质疑作者获取档案的来源，称其"无权透露"来源，引发了关于档案持有者的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://alumni.cornell.edu/cornellians/morris-worm/">The ‘ Morris Worm ’: A Notorious Chapter of the Internet ’s Infancy...</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#software engineering`, `#history of computing`, `#open source`, `#artificial intelligence`

---

<a id="item-tech-news-4"></a>
### [DeepSeek 工程师的内部视角与开源模型生态讨论](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 8.0/10

这篇文章以第一人称视角介绍 DeepSeek 的工程文化、动机以及地缘政治压力，并讨论更广泛的开放模型生态。由于未提供原文正文，具体工程实践和观点无法核实。Hacker News 讨论主要围绕开源模型的价值、本地部署、翻译偏差以及与其他 AI 公司的对比展开。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** DeepSeek 是一家以开放权重模型闻名的中国人工智能实验室，其模型发布和开源策略使其在全球开发者社区中受到关注。该文章属于工程师个人叙述，因此其中关于公司内部文化的描述应被视为作者观点，而非独立核实的事实。

**「社区讨论」** 评论者认为开源模型若能在普通用户的本地设备上完成简单任务，就可能减少对大型数据中心和大型公司的依赖；也有人将文章与 Anthropic 工程师的公开言论进行对比。另有用户指出英文翻译可能带有倾向性，并提供了更直译的中文原文和替代译文。

**标签**: `#artificial intelligence`, `#DeepSeek`, `#open source models`, `#software engineering culture`, `#technology industry`

---

<a id="item-tech-news-5"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 8.0/10

宇树在 X 宣布，已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，代码分别托管在 GitHub 的两个仓库中。视觉遥操作通过摄像头捕捉手部骨架，实时映射到 22 自由度的机器手，设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头等操作。宇树称这些技能上手简单、效果不错。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 宇树此前已推出 Dex5-S 力控灵巧手，结合力位混合控制，可模拟人手实现对物体的精准操作，并提供开源链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unitree.com/cn/Dex3-1/">Unitree Dex3-1 力控 灵 巧 手 ， 操 作 万物 - 宇 树 科技</a></li>

</ul>
</details>

**标签**: `#机器人`, `#灵巧手`, `#视觉遥操作`, `#开源`, `#宇树`

---

<a id="item-tech-news-6"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 存在严重未认证权限提升漏洞（CVSS 9.8，GHSA-qpc4-4j9q-wc9g），在 nginx 未先检查请求文件是否存在就将请求交给 PHP-FPM 的配置下，攻击者无需登录即可创建永久管理员账户。目前尚无修复版本，概念验证代码已公开，也未确认野外攻击。

telegram · zaihuapd · 12月28日 13:57

**「漏洞背景」** 该漏洞由 GHSA-qpc4-4j9q-wc9g 跟踪，是 Cacti 在特定 nginx/PHP-FPM 部署下的未认证认证绕过。多个安全分析确认其影响 Cacti 1.2.0 至 1.2.31，CVSS 评分为 9.8，概念验证代码已公开，截至 2026 年 12 月 28 日尚无 CVE 编号或修复版本，也未确认野外利用。

**「影响与缓解」** 运行受影响 Cacti 版本且使用上述 nginx 配置的运维人员应立即限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。在补丁发布前，这些措施是降低未认证管理员账户创建风险的主要手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://intel.threadlinqs.com/threat/TL-2026-9073">GHSA-qpc4-4j9q-wc9g Cacti Auth Bypass: Detection &amp; IOCs</a></li>
<li><a href="https://threatseye.io/blog/cacti-auth-bypass-on-misconfigured-nginx-lets-anyone-create-an-admin-account-wit">Critical Cacti Flaw Enables Unauthenticated Admin Creation</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#security vulnerability`, `#nginx/PHP-FPM`, `#authentication bypass`, `#open-source infrastructure`

---

<a id="item-tech-news-7"></a>
### [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型尚未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 8.0/10

谷歌工程师正在用 Rust 重写 Chrome 的标签页、地址栏和工具栏等顶层界面，Chromium 公开代码评审中出现两份独立原型，均未合入正式版本，工具栏原型默认关闭。谷歌同时探索用 HTML、CSS 和 TypeScript 实现顶层界面。原型覆盖 Windows、macOS、Linux 和 ChromeOS，早期测试显示新标签页启动时慢约 13 至 14 毫秒。重写不涉及 Blink 和 V8。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的顶层界面（标签页、地址栏、工具栏等）传统上使用 C++ 实现。谷歌工程师 Mitsuru Oshima 已用 Rust 构建 Chrome 的标签页、工具栏、地址栏、书签栏和侧边栏，但该原型目前仅在 Linux 上运行。谷歌并非重写整个浏览器，而是探索 Rust 与 Web 技术（HTML、CSS、TypeScript）两种方案用于顶层界面。

**「影响」** 由于原型尚未合入且默认关闭，普通用户短期内不会受到影响。对开发者而言，这代表 Chrome 团队正在评估 Rust 用于浏览器 UI 层的可行性，早期 13 至 14 毫秒的性能差距表明 Rust 方案仍需优化。若最终合入，可能影响 Chrome 在 Windows 11 和 macOS 上的 UI 渲染路径，但目前仍为实验阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/">Google engineers are rebuilding Chrome’s tabs, address bar ...</a></li>
<li><a href="https://news.ondevice-tools.com/articles/chrome-rust-rewrite-toolbar-tabs/">Chrome Rust rewrite: toolbar and tabs tested</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Chrome`, `#浏览器架构`, `#跨平台UI`, `#性能优化`

---

<a id="item-tech-news-8"></a>
### [OpenAI 称 Codex Cloud 可在 iPhone 上直接构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI Developers 12 月 28 日称，用户现可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用，无需配置 Xcode。用户在桌面端或移动端描述想做的 iOS 应用，即可在对话旁看到实时预览并随时迭代。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift，并新增 Flip 按钮，可在半空中点按。该消息目前主要来自 OpenAI 的演示，尚不足以证明该能力已广泛可用或达到重大版本发布级别。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统 iOS 应用开发通常需要配置 Xcode 等开发环境，而 Codex Cloud 将 iOS 应用构建、代码修改与实时预览集成到 iPhone 对话中，试图跳过这一配置步骤。

**标签**: `#OpenAI`, `#Codex Cloud`, `#iOS development`, `#AI coding`, `#mobile software engineering`

---

<a id="item-tech-news-9"></a>
### [Three.js 黏土动画工具开源](https://github.com/fournarin/claymation) ⭐️ 7.0/10

开源项目 Claymation 基于 Three.js，将浏览器内的黏土风格绘画与逐帧动画结合，生成具有黏土质感的定格动画效果。该项目提供表达性绘画界面和逐帧动画工作流，面向 WebGL 与计算机图形学爱好者。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「技术背景」** 黏土动画（claymation）是一种定格动画形式，通过逐帧移动可塑性材料并拍摄每一帧来制作动画。Three.js 是基于 WebGL 的 JavaScript 3D 库，常用于浏览器端三维渲染与交互应用。

**「影响与使用」** 该项目为浏览器端创意动画制作提供了一个可交互的开源工具，用户可在网页中直接进行黏土风格绘画和逐帧动画创作，无需安装专门的定格动画软件。

**「社区反馈」** 社区成员普遍赞赏该项目的绘画界面体验，有用户提到孩子们在试玩后转而玩起了真实黏土。也有评论指出其动画更接近带有黏土风格的定格动画，帧间材料差异不够丰富，缺少真人操作会带来的不完美感。

**标签**: `#Three.js`, `#WebGL`, `#Computer Graphics`, `#Animation`, `#Open Source`

---

<a id="item-tech-news-10"></a>
### [用户信任转向：Claude 桌面端安全争议与 LLM 市场低切换成本](https://de-claude.net/) ⭐️ 7.0/10

Hacker News 社区围绕 Anthropic 信任度下降展开讨论，焦点集中在 Claude Desktop 向部分安装推送疑似恶意软件、数据隐私泄露风险，以及 LLM 市场几乎不存在供应商锁定的问题。讨论者指出，云 AI 提供商可能将用户输入和提示词泄露给其他用户，且用户转向替代方案的切换成本极低。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**「背景说明」** Claude Desktop 是 Anthropic 推出的桌面客户端应用，用户通过该客户端与 Claude 模型交互。LLM 市场目前由多家提供商竞争，用户可在不同模型间切换而无需深度集成锁定，这使得供应商信任度变化可能迅速影响用户留存。

**「影响分析」** 对于依赖云 AI 处理敏感代码或商业数据的开发者而言，此次讨论凸显了将提示词和输入发送至云端提供商的隐私风险。有开发者正在寻找类似 Claude Code 但使用本地 AI 的替代方案，表明桌面端安全争议可能推动本地化 AI 工具的需求增长。

**「社区观点」** cmiles8 认为 LLM 市场不存在护城河且切换成本几乎为零，Anthropic 可能在一夜之间从受信赖变为不受信赖，用户随即迁移。NetOpWibby 则提出核心疑问：Claude 的可行替代方案是什么，反映出社区在信任危机下对替代选项的不确定。

**标签**: `#AI Privacy`, `#Software Security`, `#LLM Market`, `#Vendor Switching`, `#Cloud AI`

---

<a id="item-tech-news-11"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因资金不足已停止维护，这对依赖该文档的开发者构成直接影响。该项目自 2004 年起由 Michael Kerrisk 维护，2020 年起 Alejandro Colomar 加入共同维护，目前维护工作已中断。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「项目背景」** Linux man-pages 项目自 2004 年由 Michael Kerrisk 维护，2020 年起 Alejandro Colomar 加入作为共同维护者。该项目为 Linux 系统调用、库函数和核心工具提供权威的 man 手册页，是开发者日常使用的核心文档资源。

**「影响」** man-pages 停止维护意味着 Linux 系统调用和库函数的官方文档将不再更新，新接口和变更可能无法及时反映。依赖该文档的开发者需要关注替代文档来源或自行验证系统行为。

**「社区讨论」** 社区讨论聚焦于 AI 对技术写作岗位的影响以及 man-pages 维护中断的损失。有评论指出技术写作岗位受 AI 冲击最严重，大量文档工程师被裁员；也有用户分享了用 Claude 撰写文档的体验，认为产出质量参差不齐且需要大量人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#technical documentation`, `#software engineering`, `#AI impact`

---

<a id="item-tech-news-12"></a>
### [Claude Desktop 隐藏设备检查工具曝光](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

社区工具 LayoutXML/Umber-Finch-check 帮助用户检查 Claude Desktop 是否在本地运行了未公开的加密设备检查。该工具通过 GitHub 仓库提供，用户可据此判断自己的计算机是否受到影响。讨论聚焦于 AI 桌面应用中的透明度、隐私和遥测问题，但目前没有独立验证结果。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景说明」** 桌面应用通常会在后台收集设备或环境信息并回传服务端，但用户往往无法直接看到这些行为。此次讨论的核心争议在于 Claude Desktop 是否运行了未在隐私政策中说明的加密可执行检查，以及这种做法与普通遥测有何区别。

**「影响与行动」** 受影响的 Claude Desktop 用户可以使用 LayoutXML/Umber-Finch-check 检查本机是否运行过该隐藏设备检查。由于来源未提供具体检测步骤、触发条件或 Anthropic 回应，用户应把结果视为社区调查证据，而非已确认的安全结论。

**「社区讨论」** 部分用户认为未在隐私政策中说明的设备检查可能存在合规问题；puttycat 和 \_ink\_ 则质疑这与普通应用回传遥测有何本质区别。lacoolj 建议公开受影响位置与步骤，而不是只提供需要代码审查的脚本。

**标签**: `#AI applications`, `#privacy`, `#telemetry`, `#software engineering`, `#open source`

---

<a id="item-tech-news-13"></a>
### [中国发现针对 AI 开发环境的木马病毒，窃取凭据并盗用算力挖矿](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日报告称，境内发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测，可长期驻留后台，利用 CPU 和 GPU 算力运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE 等 AI 编程助手以及 Telegram、Discord 和 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景与关联信息」** Claude Code 是 Anthropic 面向终端和 IDE 的 AI 编程代理工具，支持 VS Code、Cursor 等编辑器的原生扩展；Cursor IDE 则是 Anysphere 开发的 AI 编程环境。独立技术报告也确认该木马将 Claude Code 和 Cursor 列为凭据窃取目标，与中文报道一致。此外，此前曾有恶意版本的 Claude Code Cursor 扩展被发现托管在 GitHub 上，用于窃取 API 密钥和用户凭据，表明 AI 编程工具供应链面临持续威胁。

**「影响与建议」** 使用 Claude Code、Cursor IDE 或相关 AI 编程工具的 Windows 开发者应检查系统是否存在伪装成系统服务的可疑进程，并审查已安装的 IDE 扩展来源。该木马同时窃取浏览器和即时通信凭据，可能导致账户接管和进一步横向渗透；滥用 GPU 算力挖矿也会影响开发机性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:b0a958e72094b:0-china-warns-of-crypto-mining-malware-targeting-ai-developers/">China warns of crypto mining malware targeting AI developers</a></li>
<li><a href="https://threatnoir.com/article/devs-hit-by-trojanized-claude-code-extension-for-cursor-945365">Devs Hit by Trojanized Claude Code Extension for Cursor | ThreatNoir</a></li>
<li><a href="https://claude.com/product/claude-code">Claude Code by Anthropic | AI coding agent and assistant</a></li>

</ul>
</details>

**标签**: `#malware`, `#AI security`, `#credential theft`, `#cryptomining`, `#software supply chain`

---

<a id="item-tech-news-14"></a>
### [中国首部人工智能法草案提请人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用发展预留制度空间。草案要求建立覆盖人工智能全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 该草案是我国人工智能领域的基础性、综合性立法，立足人工智能发展形势、国内治理需求和全球治理能力建设，全面阐释自主创新、应用牵引、生态协同、开放共赢等原则。

**「影响」** 草案将人工智能治理从分散的部门规章上升为全国性法律框架，对人工智能服务提供者及相关行业用户意味着更明确的合规义务和法律责任。草案为各行业应用预留制度空间，表明监管将采取分级分类、动态适应的方式，而非一刀切限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#regulation`, `#public policy`, `#legal accountability`, `#technology industry`

---

<a id="item-tech-news-15"></a>
### [美国国防部将长鑫存储移出 1260H 中国军事企业名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部副部长决定将中国存储芯片制造商长鑫存储（CXMT）从《2021 财年国防授权法》第 1260H 条规定的“中国军事企业”名单中移除，相关通知于 12 月 29 日刊登在《联邦公报》。国防部称此次移出是为遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决，但通知明确表示这不妨碍国防部以其他或补充理由将长鑫存储重新列入名单。

telegram · zaihuapd · 12月29日 01:50

**「背景与依据」** 1260H 名单是美国国防部依据《2021 财年国防授权法》第 1260H 条编制的“中国军事企业”清单，被列入该名单的企业会面临声誉和供应链层面的限制，但并不等同于直接出口管制。路透社报道指出，此次移出直接源于上诉法院在禾赛科技诉国防部案中的判决，该判决对国防部认定企业“由中国军事拥有、控制或关联”的标准产生了约束。

**「影响与后续关注」** 对长鑫存储而言，移出 1260H 名单消除了该名单带来的直接合规压力，但 CASRAI 指出该名单只是多层限制体系中的一层，其他清单仍需逐一核查，且国防部保留了以其他理由重新列入的可能性。路透社报道显示，市场对此反应显著，美光科技和 SK 海力士股价在消息公布后双双下滑，反映出投资者对长鑫存储竞争地位改善的预期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/">US removes CXMT from Pentagon&#x27;s list of Chinese military ...</a></li>
<li><a href="https://finance.yahoo.com/markets/article/micron-sk-hynix-slide-as-us-removes-major-chinese-chipmaker-from-military-companies-list-160509261.html">Micron, SK Hynix slide as US removes major Chinese chipmaker from...</a></li>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260 H Military List — CASRAI</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#U.S.-China technology policy`, `#supply chain`, `#legal and regulatory affairs`, `#artificial intelligence infrastructure`

---

<a id="item-tech-news-16"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，称其支持 10 万亿参数以上 AI 训练，AI 算力 240 EFLOPS，系统内存 25PB、存储 350PB。该集群采用十万卡单体液冷超节点设计，官方称运行稳定性 95% 以上、系统功率 185MW。摩尔线程同时发布 AI 训练套件，包含训练诊断工具 KUAE Insight、性能仿真工具 SimuMax 等，支持强化学习常用框架。

telegram · zaihuapd · 12月29日 04:22

**「夸娥集群演进」** 摩尔线程此前已发布夸娥万卡智算集群，具备万卡级 AI 算力（高达 10 EFLOPS），并称基于特色训练优化技术能将 Kimi K2 1T 大模型的预训练性能实现接近翻倍提升。夸娥 3.0 将规模从万卡级扩展至十万卡，算力从 10 EFLOPS 提升至 240 EFLOPS，并配套训练诊断与性能仿真工具。

**「对国产 AI 基础设施的意义」** 夸娥 3.0 的发布标志着摩尔线程在国产 AI 基础设施领域从万卡级向十万卡级扩展，算力规模提升 24 倍，对大模型训练基础设施具有较高关注价值。但报道主要转述官方发布信息，独立验证和深入技术分析有限，实际训练性能和稳定性有待第三方验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260719A07U1400?adChannelId=tech">国产GPU训出世界模型，登上国际榜单，首提三 大 AI工厂_腾讯新闻</a></li>
<li><a href="https://www.eefocus.com/article/1932334.html">摩 尔 线 程 技术路 线 图全面公 开 ！ 刷新国产GPU...</a></li>

</ul>
</details>

**标签**: `#AI基础设施`, `#GPU与智算集群`, `#大模型训练`, `#国产芯片`, `#系统工程`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 发布的 MAGI-2 是一个 482B 参数的扩散 Transformer，能同时生成视频和立体音频，其 MoE 架构带来了巨大的显存和部署挑战。vLLM-Omni 团队在 Day-0 即完成了对该模型的全面支持，涵盖了从 CUDA 到 Intel XPU 再到华为升腾的多条硬件路径。

**「方案」** MAGI-2 的核心架构是 40 层 Transformer，其中 36 层为多头潜在混合专家（MHL MoE），每层有 16 个路由头各含 256 个专家，每个 token 激活 128 个专家。vLLM-Omni 按路由头进行专家分片：8 路 Ulysses 并行下每个 GPU 拥有 2 个路由头及其 512 个专家，使专家选择和输出归约可在本地完成，仅通过两次 all-to-all 通信交换激活值。在精度方面，FlashInfer 的 NVFP4 量化将路由专家从 BF16 转为 4 位权重和激活，使 8 卡 B300 的峰值显存从 173.42 GiB 降至 89.41 GiB（降幅 48.4%），生成时间仅从 113.36 秒微降至 111.58 秒，但 RGB 误差从 1.44 升至 7.23。在注意力优化上，Sol-Attn 将序列分块为 64 token 的块，对视频块使用块摘要近似而保持音频、文本和参考块稠密，在 RTX PRO 6000 上 93,795 token 时实现 3.55 倍加速。升腾 950 NPU 上则使用 MindIE-SD 的 EagleQBSA 稀疏注意力，对 Q 和 K 做 INT8 量化、V 做 FP8 量化，并在前 2 步和后 2 步保持全稠密。部署层面，vLLM-Omni 支持分布式层卸载（DLO）、混合分片数据并行（HSDP）、合并 LoRA、Cache-DiT 缓存以及多种并行策略（Ulysses、Ring attention、AllGather-KV 等）。在 8 卡 B300 上，优化后离线生成时间从 131.12 秒降至 120.57 秒（8.0%），4 卡上从 306.87 秒降至 246.03 秒（19.8%），且所有输出数组与基线完全一致。

**「启示」** MAGI-2 的 Day-0 部署表明，对于超大规模 MoE 扩散模型，通过专家分片、精度量化和稀疏注意力的组合可以在不显著牺牲生成质量的前提下大幅降低显存需求和推理延迟，而这些架构层面的工程经验可迁移至其他 MoE 扩散模型的部署。

**标签**: `#vLLM-Omni`, `#Mixture-of-Experts`, `#diffusion transformers`, `#GPU inference optimization`, `#quantization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** RL 训练中，推理集群需要持续跟上策略权重的更新，但随着模型和集群规模扩大，权重同步、请求调度以及训练与推理之间的数值一致性都可能成为端到端训练的瓶颈。vime v0.4.0 针对这些问题，进一步整合 vLLM，并在多硬件平台上提供统一的 RL 训练流程。

**「方案」** vime 将分布式全异步 rollout 扩展到多个 Ray 节点：各 worker 按需领取任务，全局调度器从跨节点收集的样本组动态组装训练批次；结合 vLLM 的 PipelineRL，在权重同步期间暂停解码并保留请求状态和 KV cache，避免重新计算前缀。作者在 2×16 NPU、Qwen3.5-35B-A3B、全局 batch 256 和 16K 响应上限下测得 rollout 单步时间从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐从 5,576 升至 6,648 tokens/s（+19.22%）。权重更新方面，vime 接入 vLLM 原生 Weight Transfer 框架，用 HTTP API 协调暂停、恢复、元数据交换和版本跟踪，将更新协调与张量传输解耦； colocated 场景通过共享显存的 IPC 传输，分离设备时经 NCCL 广播，跨集群则可发布完整 checkpoint 或增量更新。针对 disaggregated 部署中相邻 RL 步权重变化通常稀疏的特点，Megatron worker 在首次同步保存本地分片快照，后续逐位比对并只发送变化值及索引，rollout 端原地应用；PPO critic-only warmup 期间甚至可不传输 actor 权重。作者在 Qwen3-30B-A3B 上测得平均更新负载从 56.87 GiB 降至 0.38 GiB（−99.33%），关闭 packing 时同步时间从 31.63 秒降至 12.58 秒（−60.2%），并验证稀疏同步模型与完整 checkpoint 在相同输入下产生完全一致的 token 序列、log 概率和结束原因，但当前仅支持未打包传输。在线投机解码方面，DSpark 和 EAGLE3 草稿模型可随策略在线训练，复用 Actor 计算资源并在 old-logprob 阶段收集中间特征训练，每轮发布权重快照给运行中的 vLLM 引擎而无需重启。30 轮 GRPO 实验中，DSpark 将平均 rollout 时间从 93.1 秒降至 46.0 秒（2.02×），端到端步时从 178.3 秒降至 147.0 秒（1.21×），平均接受长度 3.00、接受率 66.6%，均优于 EAGLE3 的 2.59 和 53.1%；在线更新草稿模型相比冻结版本，接受指标差距从 0.11 tokens/3.7 个百分点扩大到 0.25 tokens/8.3 个百分点，表明在线更新有助于草稿模型跟上策略演化。可靠性上，Weight Checker 通过 checksum 验证初始权重同步，Trace Replay 固定输入输出序列以定位首个概率分歧点，Score Centering 则结合截断重要性采样减轻策略梯度漂移；故障恢复支持请求级中止与部分 rollout 续跑、rollout 引擎隔离重启，以及复用已保存样本和 checkpoint 回滚。硬件方面，更新后的 Accelerator 接口让各后端自行处理设备管理、资源调度和通信，新增 Ascend NPU 原生支持（覆盖 dense、MoE、多模态及 colocated/disaggregated 布局），并为 AMD ROCm 7.15 建立专用 CI 和构建配方，修复 colocated 部署的 IPC 与 NIXL 加载问题。

**「启示」** vime v0.4.0 的核心论点是：高性能 RL 训练的关键在于把更新协调与张量传输解耦、利用权重变化的稀疏性、保留 KV cache，并提供可诊断的一致性工具，而非单纯堆叠算力。这些机制在 NVIDIA CUDA、升腾 NPU 和 AMD ROCm 上以统一工作流落地，为大规模异步 RL 训练提供了可迁移的系统设计经验。

**标签**: `#RL training`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [从 AI 押注到石油冲击：2026 年市场六大主题回顾](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

CNBC 年终回顾显示，2026 年标普 500 指数从 3 月低点上涨逾 20%后于 10 月 6 日创下 7818.93 点历史新高，但 11 月又进入回调；伊朗战争导致霍尔木兹海峡航运量骤降近 96%，美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元。美联储在新主席 Kevin Warsh 领导下于 9 月和 12 月两次加息，将基准利率升至 4.00%至 4.25%；比特币同期下跌逾 45%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年 2 月底爆发的伊朗战争扰乱了全球能源运输关键通道，迫使产油国改道沙特红海港口延布出口原油；与此同时，华尔街对 AI 板块的估值与支出担忧升温，英伟达在 11 月因 CEO 黄仁勋未来不确定性而股价单月下跌逾 25%。

**「影响」** 汽油价格上涨和美联储加息直接推高了美国消费者借贷成本并重新点燃通胀担忧，而比特币暴跌逾 45%及加密货币市场的解密安全担忧则推动花旗分析师认为实物黄金需求可能因此获得支撑。

**标签**: `#equity markets`, `#oil and energy`, `#monetary policy`, `#artificial intelligence`, `#bitcoin`

---

<a id="item-finance-news-2"></a>
### [特朗普称美联储是美国“最危险的敌人”，要求降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

特朗普周日公开称美联储是美国“最危险的敌人”，并要求降低利率；美联储 12 月 9 日将联邦基金利率维持在 4%–4.25%，11 月通胀率为 3.7%，高于 2%目标。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 美联储 12 月 9 日将基准利率上调 25 个基点至 4%–4.25%，主席凯文·沃什表示通胀仍然过高；特朗普此前已多次施压降息，其助手娜塔莉·哈普曾致信美联储理事要求降息。

**「影响」** 特朗普的公开施压可能加剧美联储在通胀仍高于目标的情况下面临的政治压力，但文章未报道任何新的政策行动或市场反应。

**标签**: `#Federal Reserve`, `#U.S. monetary policy`, `#interest rates`, `#U.S. fiscal costs`, `#political pressure on central banks`

---

<a id="item-finance-news-3"></a>
### [工行、农行、建行计划 2027 年网络安全预算增长约 10%至 15%](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

路透社 12 月 28 日援引三名知情人士称，工商银行、农业银行和建设银行计划将 2027 年网络安全预算提高约 10%至 15%，以防范 AI 辅助黑客攻击并改造加密系统。其中一家银行计划增加约 15%，而其今年增幅不到 5%。

telegram · zaihuapd · 12月28日 12:09

**「背景」** 抗量子密码改造指为应对未来量子计算机可能破解现有加密技术而进行的系统升级，一家国有大行每年相关费用可能超过 5000 万元；自 10 月以来至少四家银行已发布相关采购信息。

**标签**: `#Chinese banking`, `#cybersecurity spending`, `#post-quantum encryption`, `#AI security threats`, `#bank technology budgets`

---
{% endraw %}
