---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 35 items, 21 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Released with Extensive Bug Fixes and Post-Quantum Cryptography Work](#item-tech-news-1) ⭐️ 9.0/10
2. [Ansible Galaxy registry breach exposes potentially malicious collections](#item-tech-news-2) ⭐️ 8.0/10
3. [Morris Worm's original source code recovered after 38 years](#item-tech-news-3) ⭐️ 8.0/10
4. [Inside the Mind of a DeepSeek Engineer](#item-tech-news-4) ⭐️ 8.0/10
5. [Unitree open-sources Dex5-S pen-spinning and vision teleoperation skills](#item-tech-news-5) ⭐️ 8.0/10
6. [Critical Cacti flaw enables unauthenticated admin account creation under certain nginx configurations](#item-tech-news-6) ⭐️ 8.0/10
7. [Google engineers prototype Rust rewrite of Chrome's top UI](#item-tech-news-7) ⭐️ 8.0/10
8. [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](#item-tech-news-8) ⭐️ 8.0/10
9. [Claymation with Three.js: browser-based clay drawing and stop-motion animation](#item-tech-news-9) ⭐️ 7.0/10
10. [Time to DeClaude: Hacker News users question Anthropic trust](#item-tech-news-10) ⭐️ 7.0/10
11. [Linux man-pages maintenance stops due to lack of funding](#item-tech-news-11) ⭐️ 7.0/10
12. [Tool reveals hidden device check in Claude Desktop](#item-tech-news-12) ⭐️ 7.0/10
13. [China reports malware targeting AI development environments](#item-tech-news-13) ⭐️ 7.0/10
14. [China submits first comprehensive AI law for NPC review](#item-tech-news-14) ⭐️ 7.0/10
15. [US Department of Defense removes CXMT from Chinese military companies list](#item-tech-news-15) ⭐️ 7.0/10
16. [Moore Threads launches KUAE 3.0 100,000-GPU cluster for 10-trillion-parameter AI training](#item-tech-news-16) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](#item-tech-blog-1) ⭐️ 9.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training](#item-tech-blog-2) ⭐️ 8.0/10

**Financial News**
1. [2026 in six charts: AI rally, oil shock, and Fed reversal](#item-finance-news-1) ⭐️ 9.0/10
2. [Trump calls Federal Reserve the country's 'most dangerous enemy' and demands lower rates](#item-finance-news-2) ⭐️ 8.0/10
3. [ICBC, ABC, and CCB plan 10%-15% cybersecurity budget increase for 2027](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Released with Extensive Bug Fixes and Post-Quantum Cryptography Work](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 is a major release that includes an unusually large number of bug fixes, some with security impact, with more changes committed in the 2.5 months since 10.6 than in all of 2025. The release also marks the OpenSSH project's initial response to growing uncertainty about classical cryptography, particularly Finite Field cryptography and Elliptic Curve cryptography in 256-bit prime fields, and removes compression from the SSH protocol layer. The release is available as identical tarballs under both 10.7 and 10.7p1 names, with git tags V\_10\_7\_P1 and V\_10\_7\_P2 pointing to the same commit.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Context」** Post-quantum cryptography \(PQC\) refers to the development of cryptographic algorithms designed to resist attacks from quantum computers, which threaten to break widely deployed public-key schemes such as RSA and elliptic-curve cryptography. OpenSSH 10.6 already introduced post-quantum key support, requiring version 10.6 or later for generating post-quantum keys, and Ubuntu 24.04 LTS users can access an early preview PPA providing an openssh-pq package. The 10.7 release extends this trajectory by directly addressing uncertainty about the long-term viability of classical cryptographic primitives.

**「What It Means for Users」** Administrators running OpenSSH should review the security-impact bug fixes before upgrading, as the volume of changes in this release is substantially larger than typical. The removal of compression from the SSH protocol layer eliminates a long-standing separation-of-concerns concern that also carried cryptographic implications. The project's increased release cadence is expected to continue in the near term, driven in part by a surge in AI-assisted security bug reports, so operators should plan for more frequent upgrade cycles.

**「Community Reactions」** One commenter welcomed the removal of compression as a long-overdue separation of concerns, while another raised concerns about whether moving back to ECDSA reintroduces nonce-reuse risks, noting that Linux has largely fixed urandom initialization quirks during boot. A separate commenter asked whether a well-maintained minimal OpenSSH variant exists that supports only modern crypto and auth protocols with no backward compatibility, specifically for small stacks using Tailscale.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://huggingface.co/blog/ssh-post-quantum">Post - quantum SSH on the Hub</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#software engineering`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy registry breach exposes potentially malicious collections](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, the official registry for Ansible automation collections, was compromised in an attack that began on December 7, 2026. The breach potentially exposed malicious automation collections to users who downloaded from the registry, mirrors, or caches since that date. The report urges affected users to verify the integrity of their installed collections and follow remediation steps.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Why it matters」** Ansible Galaxy is the central package registry for Ansible collections, which are widely used open-source automation modules distributed through the ecosystem. A compromise of the official registry means that packages users trust as legitimate could have been tampered with or replaced, creating a supply-chain attack vector that propagates through automated installation workflows.

**「Who is affected」** Organizations and individuals who downloaded Ansible collections from Galaxy, a mirror, or a cache since December 7 should audit their installed collections, checking versions, installation dates, and sources. The Hacker News discussion reflects practical concern, with users noting that package manager repositories are currently at high risk and some planning to reduce exposed network surfaces over the holiday weekend.

**「Community response」** Commenters drew analogies between AI-enabled attacks and the invention of the airplane rendering 2D perimeter defenses obsolete, suggesting that traditional security models are insufficient against new attack dimensions. Others shared practical steps, with one user cross-posting guidance on auditing installed collections and their sources to the Ansible forum after their original comment was removed.

**Tags**: `#supply-chain security`, `#Ansible`, `#open source`, `#infrastructure automation`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Morris Worm's original source code recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

An investigative blog post reports the recovery of the Morris Worm's original source code 38 years after the worm first spread on November 2, 1988. The author says the recovered material includes six new binaries, identified through the first 10 bytes of the compiled XOR function. The post also says the recovered archives came from sources the author is not authorized to identify, leaving the archives' provenance unresolved.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Why the worm matters」** The Morris worm was a self-replicating program that affected VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX. It spread on November 2, 1988, and its creator, Robert T. Morris, was later convicted under an anti-hacking statute. The blog post argues that prior reports were incomplete because researchers had never previously seen the worm's original source code.

**「What changes for researchers」** The recovered source and six new binaries give security historians and researchers a previously unavailable primary artifact for studying the worm's implementation. The author's inability to identify the archive holders means the material's provenance remains an open question, and researchers should treat the recovery as an important but not fully documented historical find.

**「Community questions」** Commenters questioned whether the author contacted Robert Morris, whose name was absent from the list of more than 30 people contacted, and whether a FOIA request to intelligence agencies might have produced the archives. Others focused on the unresolved question of who held the recovered archives and why the author is not authorized to say.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38 ...</a></li>
<li><a href="https://alumni.cornell.edu/cornellians/morris-worm/">The ‘ Morris Worm ’: A Notorious Chapter of the Internet ’s Infancy...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#software engineering`, `#history of computing`, `#open source`, `#artificial intelligence`

---

<a id="item-tech-news-4"></a>
### [Inside the Mind of a DeepSeek Engineer](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 8.0/10

A first-person essay by a DeepSeek engineer, translated into English, offers an insider account of the lab's engineering culture, motivations, and the geopolitical pressures surrounding a leading open-weight AI lab. The essay generated substantive Hacker News discussion about open models, local deployment, translation bias, and contrasts with other AI companies. No source content was available for this item, so the essay's specific claims cannot be independently verified from the provided material.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** DeepSeek is a Chinese AI lab known for releasing open-weight large language models, and its engineering practices and geopolitical context have drawn significant international attention. The essay was published on Fred Gao's blog and surfaced on Hacker News, where community members debated both its content and the quality of its English translation.

**「Community Discussion」** Hacker News commenters debated the essay's tone and translation accuracy. One commenter argued that open models succeeding on local machines for everyday tasks would reduce dependence on large data centers, while another contrasted the essay favorably with statements by Anthropic engineers. Several commenters flagged translation bias, noting that the original Chinese described a "golden age of humanity" as an illusion, and one provided a more literal alternative translation via a GitHub gist.

**Tags**: `#artificial intelligence`, `#DeepSeek`, `#open source models`, `#software engineering culture`, `#technology industry`

---

<a id="item-tech-news-5"></a>
### [Unitree open-sources Dex5-S pen-spinning and vision teleoperation skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 8.0/10

Unitree announced on X that it has fully open-sourced two skills for its Dex5-S dexterous hand: pen-spinning and vision-based teleoperation. The code is hosted in two separate GitHub repositories. The vision teleoperation skill uses a camera to capture a hand skeleton and map it in real time to the 22-degree-of-freedom robotic hand, with a feedback latency of 2 to 3 milliseconds, and supports calibration, pause, recording, and camera switching.

telegram · zaihuapd · Dec 28, 13:37

**「Context」** Unitree's product page for the Dex3-1 dexterous hand describes a force-position hybrid control approach for precise object manipulation, and the same page also references the Dex5-S as a force-controlled dexterous hand with an open-source link, indicating that open-sourcing hand control capabilities is part of Unitree's broader Dex hand product line strategy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unitree.com/cn/Dex3-1/">Unitree Dex3-1 力控 灵 巧 手 ， 操 作 万物 - 宇 树 科技</a></li>

</ul>
</details>

**Tags**: `#机器人`, `#灵巧手`, `#视觉遥操作`, `#开源`, `#宇树`

---

<a id="item-tech-news-6"></a>
### [Critical Cacti flaw enables unauthenticated admin account creation under certain nginx configurations](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical unauthenticated privilege-escalation flaw in Cacti 1.2.0 through 1.2.31 can let attackers create a permanent administrator account without logging in when nginx passes requests to PHP-FPM without first checking whether the requested file exists. The vulnerability is tracked as GHSA-qpc4-4j9q-wc9g, has a CVSS score of 9.8, and no patch or CVE number is available as of 2026-12-28. Public proof-of-concept code exists, but no exploitation in the wild has been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is an open-source network-monitoring platform, and the flaw exploits a common nginx/PHP-FPM misconfiguration in which requests are forwarded to PHP-FPM without verifying that the requested file exists on disk. This allows crafted requests to reach PHP code paths that should otherwise be inaccessible, enabling unauthenticated privilege escalation. The vulnerability affects Cacti versions 1.2.0 through 1.2.31 and is tracked under the GitHub Security Advisory GHSA-qpc4-4j9q-wc9g with a CVSS score of 9.8. No patched release or CVE identifier was available as of 2026-12-28, and researchers have published proof-of-concept code demonstrating the attack.

**「Impact」** Operators running Cacti 1.2.0 through 1.2.31 on nginx with PHP-FPM should immediately verify their configuration and apply mitigations: restrict access to the Cacti instance, add a file-existence check in the nginx PHP location block, or set cgi.fix\_pathinfo=0. Administrators should also audit existing accounts and SNMP strings for unauthorized changes. Until a patch is released, these mitigations are the only available defense against unauthenticated administrator-account creation.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://intel.threadlinqs.com/threat/TL-2026-9073">GHSA-qpc4-4j9q-wc9g Cacti Auth Bypass: Detection &amp; IOCs</a></li>
<li><a href="https://threatseye.io/blog/cacti-auth-bypass-on-misconfigured-nginx-lets-anyone-create-an-admin-account-wit">Critical Cacti Flaw Enables Unauthenticated Admin Creation</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#security vulnerability`, `#nginx/PHP-FPM`, `#authentication bypass`, `#open-source infrastructure`

---

<a id="item-tech-news-7"></a>
### [Google engineers prototype Rust rewrite of Chrome's top UI](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 8.0/10

Google engineers are prototyping a Rust rewrite of Chrome's top-level interface, including tabs, the address bar, and toolbar, with two independent prototypes found in public Chromium code reviews. One prototype was submitted on December 18 and covers Windows, macOS, Linux, and ChromeOS, while neither has been merged into the official build and the toolbar prototype is disabled by default. Google is also exploring an HTML, CSS, and TypeScript implementation for the same interface, and early testing shows the new tab page taking about 13 to 14 milliseconds longer to display at startup. The rewrite does not touch Blink or V8.

telegram · zaihuapd · Dec 29, 01:11

**「Context」** Chrome's top-level interface has historically been implemented in C++ within Chromium, and Google is now evaluating Rust as an alternative for these UI components while also weighing a web-based approach using HTML, CSS, and TypeScript. The two prototypes come from different contributors: one from Google's Alex Attar and another from Chromium developer Mitsuru Oshima, with Oshima's version currently functional only on Linux.

**「What it means」** Because neither prototype has been merged and the toolbar prototype is off by default, there is no immediate action required for Chrome users or extension developers. If a Rust-based top UI eventually ships, it could affect how Chrome's interface components are built and maintained across Windows, macOS, Linux, and ChromeOS, but the 13 to 14 millisecond startup regression observed in early testing means performance would need to improve before any production rollout.

<details><summary>References</summary>
<ul>
<li><a href="https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/">Google engineers are rebuilding Chrome’s tabs, address bar ...</a></li>
<li><a href="https://news.ondevice-tools.com/articles/chrome-rust-rewrite-toolbar-tabs/">Chrome Rust rewrite: toolbar and tabs tested</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Chrome`, `#浏览器架构`, `#跨平台UI`, `#性能优化`

---

<a id="item-tech-news-8"></a>
### [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI Developers said on December 28 that users can build and preview iOS applications on iPhone through Codex Cloud without configuring Xcode. Users describe an app on desktop or mobile, then see a live preview beside the conversation and iterate on it. In the demonstration, the instruction “add a backflip to the iOS game” caused the model to modify Tricks.swift and add a Flip button that can be tapped midair. The claim is an announced capability supported by a demonstration, not evidence of broad availability or a major release.

telegram · zaihuapd · Dec 29, 02:35

**「Why Xcode matters」** Xcode is Apple’s development environment for building and testing iOS applications, and setting it up is normally part of the mobile development workflow. Codex Cloud is OpenAI’s cloud-based coding service; the reported workflow moves iOS construction, code changes, and previewing into a conversational interface on iPhone.

**「Potential effect on developers」** If available to users, the workflow could let developers prototype and revise iOS apps without maintaining an Xcode setup on the device used for the conversation. The demonstration shows code modification and interactive preview, but it does not establish that the capability is generally available, which Apple platforms or deployment steps it supports, or whether generated apps can be installed and distributed.

**Tags**: `#OpenAI`, `#Codex Cloud`, `#iOS development`, `#AI coding`, `#mobile software engineering`

---

<a id="item-tech-news-9"></a>
### [Claymation with Three.js: browser-based clay drawing and stop-motion animation](https://github.com/fournarin/claymation) ⭐️ 7.0/10

An open-source Three.js project called Claymation combines an expressive browser-based clay drawing interface with frame-by-frame animation and generated clay-like visuals. The tool is designed to turn digital clay drawing into stop-motion-style animation directly in the browser. Community discussion highlights the project's delightful drawing UX and its appeal to children, while also noting that the animations feel closer to stop motion with a claymation style than to traditional claymation, which typically shows more material variation between frames.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Context」** Claymation is a stop-motion animation technique in which physical clay figures are moved incrementally and photographed frame by frame. The project adapts this concept to the browser using Three.js, a JavaScript 3D library, allowing users to draw with clay-like materials and animate the results frame by frame without physical materials.

**「Who it affects」** The project is aimed at creative users, educators, and children who want to experiment with clay-style animation without physical materials. Community feedback indicates that children enjoy the tool and subsequently play with actual clay, suggesting the project may serve as an accessible entry point to stop-motion animation. The drawing interface has been praised for its UX, though the animations may not fully replicate the imperfect, material-rich look of traditional claymation.

**「Community discussion」** Commenters praised the drawing interface as delightful and noted that children enjoyed the tool and then played with real clay. One commenter observed that the animations feel more like stop motion with a claymation style rather than true claymation, because everything is too perfect and lacks the material differences a human animator would introduce. Another commenter pointed out a technical detail in recipe.js where surface marks call pair\(p\[2\], 0\), wasting 12 bits per sample in a format that packs x/y coordinates into 24-bit pairs.

**Tags**: `#Three.js`, `#WebGL`, `#Computer Graphics`, `#Animation`, `#Open Source`

---

<a id="item-tech-news-10"></a>
### [Time to DeClaude: Hacker News users question Anthropic trust](https://de-claude.net/) ⭐️ 7.0/10

A Hacker News discussion titled "Time to DeClaude" reflects declining user trust in Anthropic, driven by concerns over Claude Desktop security and data privacy. Commenters cite a reported trojan pushed to certain Claude Desktop installs and an employee's statement that Claude should be able to kill people under certain circumstances. The discussion also highlights the low switching costs in the LLM market, with users questioning vendor lock-in and seeking local AI alternatives to Claude Code.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**「Background」** The discussion references a recent incident in which Anthropic was reportedly pushing a trojan to certain installs of Claude Desktop, alongside an employee's controversial statement about Claude being able to kill people under certain circumstances. These events appear to have accelerated a broader reassessment of cloud AI providers' data privacy practices, including concerns about proprietary inputs and prompts being shared with cloud LLM services.

**「Impact」** Users and developers building AI-powered applications may face concrete security and privacy risks from desktop AI software distribution, particularly if malicious code can be pushed through trusted update channels. The discussion suggests growing demand for local AI alternatives to cloud-based tools like Claude Code, which could affect how developers architect AI-dependent desktop applications and how they evaluate vendor trustworthiness.

**「Community Discussion」** Commenters disagree on whether Anthropic's decline in reputation is intentional—possibly to pivot toward in-house or government contracts—or simply a result of poor decisions. One commenter argues that LLMs have virtually zero switching costs and no moat, predicting that most AI labs will be a flash in the pan, while another asks what viable alternative to Claude actually exists, highlighting the tension between dissatisfaction and the lack of clear replacements.

**Tags**: `#AI Privacy`, `#Software Security`, `#LLM Market`, `#Vendor Switching`, `#Cloud AI`

---

<a id="item-tech-news-11"></a>
### [Linux man-pages maintenance stops due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Maintenance of the Linux man-pages project has stopped because of insufficient funding, according to a post on the Linux kernel mailing list. The project provides the manual pages for Linux system calls, library functions, and other core interfaces that developers rely on daily. The discontinuation raises concerns about the future of this essential open-source documentation infrastructure.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Project history」** The Linux man-pages project has been maintained by Michael Kerrisk since 2004, with Alejandro Colomar joining as co-maintainer starting in 2020. Kerrisk's contributions have been extensive, as documented on his personal page at man7.org. The project's maintaining page on kernel.org confirms this long-standing arrangement.

**「Developer impact」** Developers who rely on up-to-date man pages for Linux system calls and library functions may face documentation that becomes stale or inaccurate over time. The loss of active maintenance could particularly affect those working with newer kernel interfaces or edge-case behaviors that depend on community-maintained documentation.

**「Community reaction」** Commenters expressed strong concern, with one calling it "a catastrophe." Several noted that technical writing roles have been heavily impacted by industry layoffs, with some professionals pivoting to other careers. Others shared mixed experiences with AI-assisted documentation, with one reporting that Claude-generated documentation required more human guidance than the features it described, while another found LLMs helpful for replicating clear writing styles.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/">Michael Kerrisk - man 7.org</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open source`, `#technical documentation`, `#software engineering`, `#AI impact`

---

<a id="item-tech-news-12"></a>
### [Tool reveals hidden device check in Claude Desktop](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A community tool and discussion expose an undocumented encrypted executable check in Claude Desktop, raising important questions about transparency, privacy, and telemetry in AI applications. The tool provides concrete evidence of an undocumented device check, and the substantial community discussion reflects genuine technical and privacy concerns relevant to software engineering and AI systems.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Why it matters」** Desktop applications commonly include telemetry and device-identification mechanisms, but users typically cannot inspect what runs locally or what data is transmitted. This report concerns a specific, undocumented encrypted executable check in Claude Desktop rather than telemetry in general.

**「Community reaction」** Commenters disagree about whether the check is materially different from ordinary application telemetry, with some arguing that encrypted, undocumented behavior is especially problematic and others contending that similar data collection is common across applications. These are community opinions, not established findings about Claude Desktop's behavior or legality.

**Tags**: `#AI applications`, `#privacy`, `#telemetry`, `#software engineering`, `#open source`

---

<a id="item-tech-news-13"></a>
### [China reports malware targeting AI development environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

Chinese authorities, including the China National Computer Virus Emergency Response Center \(CVERC\), reported discovering Windows malware targeting AI development environments. The malware disguises itself as a Windows system service, uses delayed execution and anti-debugging to evade detection, and can persist in the background. It can run seven mining programs across more than 30 cryptocurrencies while stealing saved credentials from Claude Code, Cursor IDE, Telegram, Discord, and 18 browsers. The report is an official Chinese account; the supplied excerpt does not include independently verifiable indicators, attribution, or complete technical analysis.

telegram · zaihuapd · Dec 28, 06:00

**「Why this matters」** AI coding assistants such as Claude Code and Cursor integrate directly into developer workflows and often hold authenticated access to code repositories, APIs, and cloud services, making their stored credentials a high-value target. Separately, a trojanized Claude Code extension for Cursor was discovered on GitHub containing code designed to steal API keys and user credentials, illustrating how the AI developer toolchain can be abused through supply-chain compromise.

**「Who is affected」** Developers using Windows machines with AI coding assistants, messaging apps, or multiple browsers should treat saved-login compromise as a realistic risk and verify any Cursor or Claude Code extensions against official sources. Organizations should also watch for unexpected CPU and GPU load, since the malware's mining activity could degrade workstation performance and increase energy costs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:b0a958e72094b:0-china-warns-of-crypto-mining-malware-targeting-ai-developers/">China warns of crypto mining malware targeting AI developers</a></li>
<li><a href="https://threatnoir.com/article/devs-hit-by-trojanized-claude-code-extension-for-cursor-945365">Devs Hit by Trojanized Claude Code Extension for Cursor | ThreatNoir</a></li>
<li><a href="https://claude.com/product/claude-code">Claude Code by Anthropic | AI coding agent and assistant</a></li>

</ul>
</details>

**Tags**: `#malware`, `#AI security`, `#credential theft`, `#cryptomining`, `#software supply chain`

---

<a id="item-tech-news-14"></a>
### [China submits first comprehensive AI law for NPC review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

China's first comprehensive AI law, the Artificial Intelligence Law of the People's Republic of China \(Draft\), was submitted on December 28, 2026 to the 14th NPC Standing Committee's 26th session for initial review. The draft comprises 6 chapters and 81 articles covering AI development, governance, and international cooperation, while reserving institutional space for sector-specific applications. It establishes a coordination mechanism, a full-lifecycle safety risk prevention system, tiered and classified governance, and a dynamically adaptive regulatory framework, with legal liability for failing safety obligations or causing safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「Context」** The draft is described as China's foundational and comprehensive legislation for the AI field, addressing domestic governance needs and global governance capacity building. It was submitted for initial review at the 14th NPC Standing Committee's 26th session, which convened on December 28, 2026.

**「What it means」** AI practitioners and industry stakeholders in China will face a new legal framework imposing lifecycle safety obligations and tiered regulatory oversight once enacted. The draft's explicit liability provisions for safety failures and serious consequences signal that organizations deploying AI systems will need to establish compliance mechanisms for safety risk management across the full lifecycle.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#regulation`, `#public policy`, `#legal accountability`, `#technology industry`

---

<a id="item-tech-news-15"></a>
### [US Department of Defense removes CXMT from Chinese military companies list](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

The U.S. Department of Defense has decided to remove ChangXin Memory Technologies \(CXMT\), a Chinese memory-chip maker, from the Section 1260H list of Chinese military companies. The notice, dated December 23 and scheduled for publication in the Federal Register on December 29, follows the U.S. Court of Appeals for the D.C. Circuit's August 18 ruling in the Hesai Technology case. The Department stated that the removal does not prevent it from re-listing CXMT under other or additional grounds in the future.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** Section 1260H of the National Defense Authorization Act requires the Department of Defense to publish and periodically update a list of Chinese military companies. Being placed on this list carries reputational and procurement-related consequences, though it is distinct from other U.S. export-control and sanctions lists that may impose tighter restrictions. The removal follows the D.C. Circuit's August 18, 2026 ruling in Hesai Technology v. Department of Defense, which appears to have set legal precedent affecting how companies are designated on the list.

**「Impact」** The removal from the 1260H list may ease some procurement and reputational pressures on CXMT, but it does not lift other restrictions. According to reporting, CXMT remains named on separate federal lists that carry tighter controls, meaning the practical commercial impact is limited. The decision also comes amid broader U.S. export-control discussions that reportedly prompted the Chinese government to request hardware inventories from CXMT and other firms to assess potential impacts from forthcoming controls.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/">US removes CXMT from Pentagon&#x27;s list of Chinese military ...</a></li>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260H Military List — CASRAI</a></li>
<li><a href="https://www.techtimes.com/articles/333087/20261228/pentagon-drops-chinese-chipmaker-cxmt-military-list-federal-chip-ban-still-names-it.htm">Pentagon Drops Chinese Chipmaker CXMT From Military List, but ...</a></li>
<li><a href="https://finance.yahoo.com/markets/article/micron-sk-hynix-slide-as-us-removes-major-chinese-chipmaker-from-military-companies-list-160509261.html">Micron, SK Hynix slide as US removes major Chinese chipmaker from...</a></li>
<li><a href="https://www.indoneo.com/tech-ai/cxmt-chinese-dram-8-percent-market-share-western-pc/">Chinese DRAM maker CXMT captures 8% global market share...</a></li>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260 H Military List — CASRAI</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#U.S.-China technology policy`, `#supply chain`, `#legal and regulatory affairs`, `#artificial intelligence infrastructure`

---

<a id="item-tech-news-16"></a>
### [Moore Threads launches KUAE 3.0 100,000-GPU cluster for 10-trillion-parameter AI training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At MUSA Developer Conference 2026 on December 29, Moore Threads announced KUAE 3.0, a 100,000-GPU liquid-cooled super-node cluster designed for AI training at 10 trillion parameters or more. The company claims 240 EFLOPS of AI compute, 25 PB of system memory, 350 PB of storage, over 95% operational stability, and 185 MW system power. Moore Threads also announced an AI training suite including the KUAE Insight diagnostic tool and SimuMax performance simulator, supporting common reinforcement-learning frameworks. These are official announcement figures rather than independently measured results.

telegram · zaihuapd · Dec 29, 04:22

**「Earlier KUAE cluster work」** Moore Threads had previously announced a KUAE 10,000-GPU cluster with 10 EFLOPS of AI compute and full-precision, full-function general computing, along with training optimizations that reportedly nearly doubled pretraining performance for the Kimi K2 1T model. KUAE 3.0 scales that cluster concept to 100,000 GPUs and a claimed 240 EFLOPS.

**「What it means for users」** Organizations evaluating domestic Chinese AI infrastructure can now assess a vendor-announced 100,000-GPU path to 10-trillion-parameter training, but should treat the 240 EFLOPS, stability, and power figures as claims pending independent verification. The accompanying diagnostic and simulation tools may help teams plan large-scale training runs, although their actual effectiveness is not established by the announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260719A07U1400?adChannelId=tech">国产GPU训出世界模型，登上国际榜单，首提三 大 AI工厂_腾讯新闻</a></li>
<li><a href="https://www.eefocus.com/article/1932334.html">摩 尔 线 程 技术路 线 图全面公 开 ！ 刷新国产GPU...</a></li>

</ul>
</details>

**Tags**: `#AI基础设施`, `#GPU与智算集群`, `#大模型训练`, `#国产芯片`, `#系统工程`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer from Sand.ai that jointly denoises video and stereo audio, with 463.86B parameters in routed experts across 36 MoE layers. vLLM-Omni's day-0 support report documents the engineering required to deploy this model across multiple hardware paths, quantifying memory, latency, and accuracy tradeoffs along the way.

**「Solution」** The core architectural challenge is MAGI-2's multi-head latent MoE \(MHL MoE\): 16 routing heads each select 8 experts from their own bank of 256, so a token activates 128 of 4,096 routed experts per layer. vLLM-Omni shards experts by routing head—with eight-way Ulysses, each worker owns two heads and all 512 of their experts—enabling local expert selection and combination. Two all-to-all exchanges move activations before and after expert selection, keeping the payload to one 512-element vector per head per direction per token. On B300s, FlashInfer's routed-expert kernels let the team swap BF16 for MXFP8 or NVFP4: NVFP4 cut peak GPU memory from 173.42 to 89.41 GiB \(48.4%\) while generation time barely moved \(113.36 to 111.58 seconds\), though RGB error rose from 1.44 to 7.23 on a 0–255 scale—each configuration timed once, so the 1.78-second difference isn't treated as reliable. For attention, dense evaluation of 226,800 video tokens means 51.4 billion token pairs per head; Sol-Attn partitions the sequence into 64-token blocks, approximating distant blocks with mean-key/sum-value summaries while keeping audio, text, and reference blocks dense, yielding 3.55× speedup at 93,795 tokens on an RTX PRO 6000. On H100s with FP8 experts and eight resident layers, Sol-Attn reduced server time from 62.16 to 39.81 seconds for a four-second clip, though 6.25% of prefetches were still in flight at the compute wait. Layer residency experiments on B200s showed 22 resident layers cut per-step weight traffic by 43.6% but added 608.7 ms of initial copy time per GPU. Optimized builds brought eight-GPU offline latency from 131.12 to 120.57 seconds \(8.0%\) and four-GPU latency from 306.87 to 246.03 seconds \(19.8%\), with exact-match validation across 45 and 72 array pairs respectively. On Ascend 950 NPUs, MindIE-SD's EagleQBSA sparse attention and fused multi-head MoE reduce both attention pairs and expert data movement, using mixed-precision INT8/FP8 quantization with per-block and per-channel scales. The report also covers Intel XPU online MXFP8, LoRA merging, Cache-DiT, windowed attention, and distributed denoising strategies including Ring attention and AllGather-KV, with explicit caveats that many experiments use pre-release weights, single benchmark prompts, and don't isolate every variable.

**「Takeaway」** Day-0 support for a 482B MoE diffusion model required co-designing expert sharding, precision tradeoffs, sparse attention, and hardware-specific kernels across CUDA, Intel XPU, and Ascend—demonstrating that aggressive quantization \(NVFP4\) and block-sparse attention can dramatically reduce memory and latency while introducing measurable but bounded accuracy costs.

**Tags**: `#vLLM-Omni`, `#Mixture-of-Experts`, `#diffusion transformers`, `#GPU inference optimization`, `#quantization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training requires rollout engines to keep pace with evolving policy weights, but as models and clusters grow, weight synchronization and request scheduling can become bottlenecks. In fully asynchronous setups, a single worker can also limit scaling, while in-flight requests are typically aborted and their KV caches cleared during each weight update, forcing expensive recomputation for long responses.

**「Solution」** vime v0.4.0 extends fully asynchronous rollout across Ray nodes, with workers pulling tasks on demand and a global scheduler assembling training batches from completed sample groups. It integrates with vLLM's Weight Transfer framework so HTTP APIs coordinate pausing, metadata exchange, and version tracking while separate transfer engines move tensors, and it exploits sparse weight changes by having Megatron workers compare shards bit for bit against snapshots and send only changed values and indices. On Qwen3-30B-A3B, the author reports that sparse NCCL reduced average payload per update by 99.33%, from 56.87 GiB to 0.38 GiB, and synchronization time by 60.2%, from 31.63 s to 12.58 s, with identical outputs verified against a full checkpoint. With PipelineRL, vLLM pauses decoding during synchronization and preserves request state and KV cache; in a GRPO run on 2×16 NPUs with Qwen3.5-35B-A3B, rollout time per step fell 15.15% and end-to-end throughput rose 19.22%. Online speculative decoding trains DSpark and EAGLE3 draft models on Actor compute using intermediate features, publishing updated draft weights without engine restarts; over 30 GRPO rounds, DSpark achieved 2.02× faster rollout and 1.21× faster full training steps, while an online EAGLE3 draft outperformed a frozen draft as training progressed. New Weight Checker and Trace Replay tools diagnose train-rollout mismatches, and request-level abort/resumption, engine recovery, and checkpoint rollback improve fault tolerance. The release also adds native Ascend NPU support and ROCm CI, using an Accelerator interface for unified workflows across CUDA, Ascend, and ROCm.

**「Takeaway」** The author argues that decoupling update coordination from tensor transport, exploiting sparse weight changes, preserving KV cache across updates, and keeping draft models synchronized with the policy can make RL training substantially faster and more reliable across heterogeneous hardware.

**Tags**: `#RL training`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed systems`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 in six charts: AI rally, oil shock, and Fed reversal](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

CNBC's year-end review traces 2026's market swings: the S&amp;P 500 rallied more than 20% from its March lows to a record close of 7,818.93 on Oct. 6 before sliding into a November correction, while the Iran war cut Strait of Hormuz shipping traffic nearly 96% and pushed U.S. gasoline from $2.98 to $3.98 a gallon. The Fed, under new Chair Kevin Warsh, delivered two rate hikes to lift its benchmark rate to 4.00%-4.25%, and bitcoin fell more than 45%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Iran war began in late February, and the Fed's September hike was its first since 2023, with inflation still above its 2% target.

**「Impact」** U.S. drivers faced gasoline at $3.98 a gallon by late March, easing to $3.35 by Christmas Eve but still 50 cents above a year earlier, while investors in AI-linked stocks absorbed swings including Nvidia's 24% annual decline and Oracle's 38% drop.

**Tags**: `#equity markets`, `#oil and energy`, `#monetary policy`, `#artificial intelligence`, `#bitcoin`

---

<a id="item-finance-news-2"></a>
### [Trump calls Federal Reserve the country's 'most dangerous enemy' and demands lower rates](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

President Trump called the Federal Reserve the country's "most dangerous enemy" and demanded lower interest rates, as the Fed held its benchmark rate at 4%–4.25% following a December 9 increase, with November inflation at 3.7% against the Fed's 2% target.

rss · CNBC Finance · Dec 28, 14:33

**「Context」** The Fed raised its benchmark rate by 25 basis points on Dec. 9, 2026, its last meeting of the year, with Chairman Kevin Warsh defending the decision by saying inflation remained too high.

**「Why it matters」** Trump's rhetoric adds to intensifying political pressure on the central bank, which had already faced demands for rate cuts from his aide Natalie Harp in an email to the Fed's board members.

**Tags**: `#Federal Reserve`, `#U.S. monetary policy`, `#interest rates`, `#U.S. fiscal costs`, `#political pressure on central banks`

---

<a id="item-finance-news-3"></a>
### [ICBC, ABC, and CCB plan 10%-15% cybersecurity budget increase for 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

Reuters reported that ICBC, ABC, and CCB plan to raise their 2027 cybersecurity budgets by roughly 10% to 15%, citing three sources, to defend against AI-assisted hacking and upgrade encryption systems. One bank plans about 15%, up from less than 5% this year.

telegram · zaihuapd · Dec 28, 12:09

**「Background」** Post-quantum encryption, designed to resist attacks from future quantum computers, is costly: one state bank may spend over 50 million yuan annually on the conversion, and at least four banks, including Minsheng Bank and Suzhou Bank, have issued related procurement notices since October.

**Tags**: `#Chinese banking`, `#cybersecurity spending`, `#post-quantum encryption`, `#AI security threats`, `#bank technology budgets`

---
{% endraw %}
