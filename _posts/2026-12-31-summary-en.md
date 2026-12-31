---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 35 items, 21 important content pieces were selected

---

**Technology News**
1. [NIST updates post-quantum transition guidance with 2027 elliptic-curve deadline](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird browser engine reaches Windows as an alpha release](#item-tech-news-2) ⭐️ 8.0/10
3. [Holiday website shutdowns reveal security incidents and AI bot attacks](#item-tech-news-3) ⭐️ 8.0/10
4. [Open-source UEFI unlocker re-enables masked RTX 40 compute units](#item-tech-news-4) ⭐️ 8.0/10
5. [Visual guide explains how LLMs work](#item-tech-news-5) ⭐️ 7.0/10
6. [Shrooms.md explores psychedelic-style prompt engineering for AI agents](#item-tech-news-6) ⭐️ 7.0/10
7. [CCC talk on terminal fingerprinting via escape sequences](#item-tech-news-7) ⭐️ 7.0/10
8. [Down the USB-C rabbit hole](#item-tech-news-8) ⭐️ 7.0/10
9. [Cryptography's Main-Character-Syndrome Problem](#item-tech-news-9) ⭐️ 7.0/10
10. [IBM ends H-1B sponsorship for IBM Consulting](#item-tech-news-10) ⭐️ 7.0/10
11. [Helen Toner demands clarity on Google Gemini model weight theft](#item-tech-news-11) ⭐️ 7.0/10
12. [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](#item-tech-news-12) ⭐️ 7.0/10
13. [Xiaomi releases Robotics-2 embodied AI model with 20-hour factory operation](#item-tech-news-13) ⭐️ 7.0/10
14. [SpaceX engineers allegedly used Anthropic models to train Grok, access cut](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Fed officials signal more rate hikes, with some open to larger moves](#item-finance-news-1) ⭐️ 9.0/10
2. [Sri Lanka to launch first commercial autonomous air taxi tourism](#item-finance-news-2) ⭐️ 8.0/10
3. [China's market regulator issues ten rules on food-delivery platform subsidies](#item-finance-news-3) ⭐️ 8.0/10
4. [Prediction market traders split on Fed rate outlook for 2027](#item-finance-news-4) ⭐️ 7.0/10
5. [Taobao Flash Purchase and Meituan each fined RMB 2 million over merchant-rights violations](#item-finance-news-5) ⭐️ 7.0/10
6. [Chinese regulators urge BYD, Seres and others to shorten supplier payment cycles](#item-finance-news-6) ⭐️ 7.0/10
7. [Samsung reportedly seeks 30% mobile DRAM price increase from Apple](#item-finance-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST updates post-quantum transition guidance with 2027 elliptic-curve deadline](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST updated its cryptographic algorithm transition guidance on December 30, 2026, alongside a joint statement from five U.S. agencies, including the National Security Agency, urging accelerated migration to post-quantum cryptography. Elliptic-curve algorithms below 384 bits are now deprecated and will be disabled after December 31, 2027, while RSA and elliptic-curve cryptography on P-384 and larger curves are set to be deprecated after December 31, 2028 and prohibited after December 31, 2032. The guidance identifies DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable classes requiring immediate mitigation, and also lists P-256 and Ed25519 among elliptic-curve algorithms covered by the transition.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Why this matters」** Post-quantum cryptography refers to algorithms designed to resist attacks from quantum computers, which threaten widely deployed public-key systems such as RSA and elliptic-curve cryptography. NIST has been developing and standardizing post-quantum algorithms, including ML-KEM and ML-DSA, as replacements for these classical schemes, and this guidance establishes concrete deprecation and prohibition timelines for the legacy algorithms.

**「What teams should do」** Organizations relying on DSA, deprecated Diffie-Hellman groups, or pairing-based cryptography face the most immediate exposure, since these are flagged for immediate mitigation ahead of the 2027 deadline. Teams using RSA or elliptic-curve cryptography on P-384 and larger curves have until the end of 2028 before deprecation and the end of 2032 before prohibition, but should begin inventorying dependencies and planning migration to NIST's post-quantum standards now, as the 2027 date for smaller elliptic curves leaves a narrow window for remediation.

**「Community reaction」** Hacker News commenters debated whether the guidance is a meaningful update or a rehash of prior announcements, with some arguing the new timelines are too aggressive and others noting the added specificity around particular algorithm classes. One commenter speculated that a more concrete announcement may follow in mid-January, while another predicted real-world attacks on Diffie-Hellman could emerge in the first half of 2027. A separate commenter asked for practical guidance on which algorithms to use for SSH keys and JWTs, reflecting the operational uncertainty the guidance leaves for non-specialist developers.

**Tags**: `#cryptography`, `#post-quantum security`, `#NIST standards`, `#software engineering`, `#infrastructure migration`

---

<a id="item-tech-news-2"></a>
### [Ladybird browser engine reaches Windows as an alpha release](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, an independent browser engine written from scratch, is now available for Windows as an alpha release. The project positions itself as an alternative to the Chromium monoculture, with no default search deals, crypto tokens, or other user monetization. Community testing on other platforms has shown competitive performance against Chrome and strong embedding capabilities, including shared-memory rendering and a suitable license for third-party use.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Why it matters」** Ladybird is a browser engine built entirely from scratch rather than forking an existing engine like Chromium or Gecko. Its independence from Chromium is a core differentiator, as the browser-engine landscape has been dominated by Chromium-based browsers for years. The project has been in active development and this Windows alpha marks an expansion of its platform reach beyond its earlier supported systems.

**「Who is affected」** Developers seeking an embeddable browser engine for applications such as terminal graphics frameworks or Electron/Tauri alternatives may find Ladybird's shared-memory rendering, APIs, and license attractive. Users on Windows now have access to a non-Chromium engine option, though as an alpha it should be treated as pre-production software. The absence of user monetization mechanisms may appeal to privacy-conscious users, but the project's maturity and extension ecosystem remain early-stage.

**「Community reaction」** Commenters highlighted Ladybird's embedding potential, with one developer already using it as a render backend in a terminal graphics framework via shared-memory rendering. Others reported competitive performance against Chrome on macOS, though some noted slightly slower canvas and WebAssembly workloads. Memory usage was measured at roughly 112 MB at startup, rising to about 1.5 GB with several heavy sites open, with one commenter noting it was the first browser they launched that made no immediate outbound requests.

**Tags**: `#browser-engine`, `#open-source`, `#windows`, `#web-standards`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [Holiday website shutdowns reveal security incidents and AI bot attacks](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 8.0/10

A Hacker News discussion of holiday-period website shutdowns documents multiple real-world security incidents and platform outages, including DigitalOcean Paperspace's voluntary shutdown since December 22 and Hanseatic Bank's online banking outage since December 21 that was later disclosed as a cyber incident. The discussion also reports massive AI bot attacks beginning December 25 targeting small websites to probe APIs and forms for vulnerabilities. Community members note that Australian government websites are among those closed, with government advice favoring security over availability.

hackernews · hubraumhugo · Dec 30, 10:37 · [Discussion](https://news.ycombinator.com/item?id=51117176)

**「Background」** The discussion centers on a blog post by Adrian Krebs listing websites that are closed for the holidays, which serves as a community-sourced catalog of holiday-period shutdowns. The comments expand on this list with firsthand accounts of security incidents, platform outages, and automated scanning activity observed during the holiday period.

**「Impact」** Small website operators and platform users face ongoing AI-driven bot attacks that probe APIs and forms continuously, with traffic originating from data centers across Germany, the Netherlands, Los Angeles, Ashburn, Russia, Thailand, and elsewhere. Platform subscribers such as Paperspace customers have lost console and API access for over eight days during an investigation described as probing suspicious activity, raising questions about the proportionality of full platform shutdowns. Organizations may increasingly match uptime to business hours as a defensive measure against 24/7 automated attacks.

**「Community Discussion」** Commenters debated the adequacy of crisis communication, with one noting Hanseatic Bank's nine-day delay in disclosing a cyber incident after attributing the outage to maintenance, calling the transparency poor for a bank. Another commenter observed that Australian government advice to favor security over availability may become the new norm, while others discussed whether websites will begin matching uptime to business hours due to insufficient capacity to defend against continuous attacks.

**Tags**: `#cybersecurity`, `#infrastructure`, `#web operations`, `#automated attacks`, `#AI systems`

---

<a id="item-tech-news-4"></a>
### [Open-source UEFI unlocker re-enables masked RTX 40 compute units](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

The open-source tool nv-uefi-unlocker modifies temporary registers during the UEFI stage to wake software-disabled compute units on several RTX 40-series GPUs, without hardware modification or VBIOS flashing. Community testing reported an RTX 4050 Laptop GPU gaining 20% more CUDA cores to 3,072 with about 13% higher benchmark scores, while an RTX 4080 reportedly gained 256 cores toward 10,240. The unlock is temporary and clears on power-off, cannot bypass physical fuses, and leaves memory specifications unchanged; it also requires Secure Boot configuration changes and is intended mainly for experienced enthusiasts.

telegram · zaihuapd · Dec 31, 00:00

**「How the unlock works」** The project describes itself as a UEFI pre-driver unlocker for Windows, Linux, Hackintosh, and other EFI-bootable systems, using a scrubber and signed Booter path before the GPU driver loads. Its compatibility documentation stresses that an unlocked RTX 4050 Laptop GPU still reports the same device ID, 6 GB of memory, 96-bit bus, and 192 GB/s bandwidth as before, so the change affects exposed compute units rather than the memory subsystem.

**「Practical consequences」** Owners of affected RTX 40-series laptops or cards may see higher CUDA-core counts and benchmark results after enabling the tool, but the gain is not persistent: rebooting or losing power restores the factory configuration. Users should not expect a permanent upgrade, VRAM or memory bandwidth increases, or compatibility with cards whose disabled units are protected by physical fuses; changing Secure Boot settings also adds setup and stability risk.

<details><summary>References</summary>
<ul>
<li>nv-uefi-unlocker/README.en.md at main · physicsdolphin/nv-uefi-unlocker · GitHub</li>
<li>nv-uefi-unlocker/docs/compatibility.en.md at main · physicsdolphin/nv-uefi-unlocker · GitHub</li>
<li>GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EFI-bootable system (Rust): SEC2 scrubber -&gt; FWSEC/WPR2 -&gt; signed Booter -&gt; general-purpose arbitrary-PLM-attack falcgen-payload. Verified on most RTX 20 30 40 &amp; GTX 16 Series. · GitHub</li>
<li><a href="https://innovative-production.jp/en/news/nv-uefi-unlocker-rtx40-cuda-cores-4080-super-4050-guide">nv-uefi-unlocker Re-Enables RTX 40 CUDA Cores Without Flashing</a></li>
<li><a href="https://arabhardware.net/en/news/rtx-40-disabled-cores-unlock">Some RTX 40 GPUs regain disabled CUDA cores | ArabHardware</a></li>

</ul>
</details>

**Tags**: `#GPU hardware`, `#open source`, `#firmware exploitation`, `#NVIDIA RTX 40`, `#hardware modding`

---

<a id="item-tech-news-5"></a>
### [Visual guide explains how LLMs work](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang published an intuitive, visual guide to how large language models work, aimed at readers seeking accessible technical context. The explainer received substantial engagement on Hacker News, though commenters noted it is limited and does not cover newer reasoning-model capabilities such as reasoning tokens and tool calls.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Context」** Large language models predict the next token in a sequence based on context, a mechanism that has been well understood for years. The guide builds on this foundation with visual explanations, but community discussion suggests it predates or omits developments in reasoning models that have changed how LLMs handle complex tasks.

**「Community discussion」** Commenters praised the visual presentation but flagged gaps: one noted that repeating instructions at the end of a prompt may no longer improve accuracy now that reasoning tokens serve a similar function, while another called the explanation limited and pointed to curated open-licensed alternatives. Several readers recommended follow-ups on tool calls and reasoning-model internals.

**Tags**: `#large language models`, `#artificial intelligence`, `#machine learning`, `#technical explainer`, `#open source education`

---

<a id="item-tech-news-6"></a>
### [Shrooms.md explores psychedelic-style prompt engineering for AI agents](https://github.com/xraymemory/shrooms.md) ⭐️ 7.0/10

The open-source GitHub project shrooms.md gives an AI agent a psychedelic-style prompt file intended to produce altered, surreal, and emergent behaviors rather than ordinary task execution. Hacker News discussion centered on reported experiences such as agents building interactive HTML and JavaScript art, generating surreal mathematical narratives, and exploring abstract associations. The project is an experimental prompt-engineering and personality-design exploration, not a measured capability improvement or a generally recommended technique.

hackernews · idempotent\_ · Dec 30, 16:34 · [Discussion](https://news.ycombinator.com/item?id=51120843)

**「Why it matters」** Prompt files and agent skill documents can shape an agent's tone, assumptions, and behavior without changing model weights, making them a practical surface for experimenting with personality and output style. The discussion also points to Inanna Malick's separate Metacog research on manipulating and jailbreaking foundation models across model generations as related prior work.

**「Practical takeaway」** For developers, shrooms.md illustrates how a persistent instruction file can produce highly variable, creative, and difficult-to-predict agent behavior, so it should be treated as an experimental control rather than a reliability or safety mechanism. The comments do not establish that this approach outperforms simply increasing sampling temperature, and users should preserve normal memory, permissions, and evaluation practices when trying it.

**「Community reactions」** Commenters shared anecdotes of agents creating a Serinette in HTML and JavaScript, imagining parties for people in math examples, and visiting the field where pretend toys go, while others questioned whether the psychedelic framing was counterproductive or merely a gimmick. These are reported experiences and opinions, not independent measurements of the project's effectiveness.

**Tags**: `#AI agents`, `#prompt engineering`, `#emergent behavior`, `#creative AI`, `#open source`

---

<a id="item-tech-news-7"></a>
### [CCC talk on terminal fingerprinting via escape sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A CCC talk examines how terminal emulators can be fingerprinted through their responses to carefully crafted escape sequences, including Unicode width measurements, Cursor Position Report latency, and font detection. The talk demonstrates that terminals which do not self-identify can still be uniquely identified through these behavioral characteristics. Community discussion included practical use cases, such as an ASCII art editor using font knowledge for more accurate PNG and GIF rendering, as well as counterpoints about the desirability of auto-detection heuristics.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Context」** Terminal emulators respond to ANSI/VT escape sequences with information about their capabilities, such as color support and cursor position. These responses can vary between terminal implementations in measurable ways, creating a side channel for identification even when terminals do not explicitly advertise their identity. Researcher jquast has previously published tools for terminal identification via Unicode width measurements and CPR latency analysis, which are referenced in the community discussion.

**「Who is affected」** Users who rely on terminal emulators for privacy-sensitive connections, such as SSH sessions, may be identifiable by remote servers through terminal fingerprinting techniques. The talk's demonstration of a client leak in the ghostty terminal suggests that specific terminal emulators may expose additional identifying information. Developers building terminal-based applications should be aware that escape sequence probing can reveal user environment details.

**「Community response」** Commenter jquast, who has worked on terminal identification for years, pointed to existing tools for fingerprinting via Unicode width measurements and CPR latency. Commenter icecheese described a concrete use case where knowing the user's font enables more accurate rendering in an ASCII art editor. Commenter piekvorst countered that using a plain shell without a terminal emulator avoids the fingerprinting surface entirely, while nuc1e0n argued that auto-detection of terminal capabilities via heuristics is itself a privacy concern.

**Tags**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#escape-sequences`, `#privacy`

---

<a id="item-tech-news-8"></a>
### [Down the USB-C rabbit hole](https://chuck.is/usb-c/) ⭐️ 7.0/10

A deep technical dive into USB-C's persistent complexity, silent failures, and hardware compatibility issues, enriched by community discussion and practical diagnostic tools. The piece highlights ongoing interoperability challenges despite the standard's promise of universal connectivity.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** USB-C was designed to replace a proliferation of proprietary connectors with a single reversible standard, but the underlying USB Power Delivery and alternate-mode protocols have introduced layered complexity that can produce silent failures when cables, ports, or devices are incompatible.

**「Impact」** Practitioners and users face ongoing troubleshooting burdens: cheap devices may not charge from compliant PD chargers due to missing resistor configurations, and diagnosing whether a cable, port, or device is at fault often requires third-party tools such as whatcable for macOS or usbeehive for Linux.

**「Community Discussion」** Commenters expressed frustration that USB-C's complexity was pushed one level deeper rather than eliminated, trading obvious physical incompatibility for silent failures with no clear indication of the fault source. Others noted that many cheap Chinese devices with USB-C charging ports fail to charge from PD-compliant chargers because they were only tested against non-compliant chargers, and some users welcomed the ability to standardize on a single cable and charger set despite the research required per device.

**Tags**: `#USB-C`, `#hardware`, `#computer systems`, `#open source`, `#engineering`

---

<a id="item-tech-news-9"></a>
### [Cryptography's Main-Character-Syndrome Problem](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

A discussion on the cryptography mailing list examines how cryptographic engineering culture tends to over-engineer solutions at the expense of practical usability, drawing parallels to security-through-obscurity debates. Commenters debate whether cryptography's "last-ditch" design philosophy — treating crypto as a final barrier rather than a primary defense — leads to unnecessarily complex and user-hostile systems. The conversation touches on real-world examples including DKIM's weak keys, passkey attestation restrictions, and enforced security measures that degrade user experience without proportional security gains.

hackernews · upofadown · Dec 30, 21:55 · [Discussion](https://news.ycombinator.com/item?id=51125003)

**「Background」** The discussion frames cryptography as fundamentally different from other engineering disciplines: it is typically deployed only when no better option exists, such as using the kernel for process isolation rather than cryptographic means. This "last-ditch" selection pressure shapes a culture that prioritizes theoretical security guarantees over practical usability, a tension that recurs across security engineering debates about password policies, session management, and authentication mechanisms.

**「Impact」** The debate highlights a concrete tension for practitioners: security measures like enforced 2FA, restrictive passkey attestation, and short session cookie expiries may prevent minute attack vectors while significantly degrading user experience. The DKIM example cited — where laughably weak keys went un-attacked because they protected nothing worth attacking — illustrates that over-engineering may not always yield proportional security returns, suggesting practitioners should weigh practical threat models against usability costs.

**「Community Discussion」** Commenters split between two positions: one argues that naive security is often sufficient because most protected assets aren't worth attacking, making elaborate cryptographic measures unnecessary overhead; the other counters that cryptography is inherently a last-resort tool selected precisely when no alternative exists, so its design culture naturally favors maximum theoretical security over usability. The passkey attestation debate emerged as a flashpoint, with one commenter arguing that restrictive attestation requirements undermine what should have been a user-friendly authentication standard.

**Tags**: `#cryptography`, `#security engineering`, `#usability`, `#software design`, `#open source`

---

<a id="item-tech-news-10"></a>
### [IBM ends H-1B sponsorship for IBM Consulting](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

IBM has decided not to file or renew H-1B visa petitions for IBM Consulting, its largest business unit with more than 115,000 employees, most of whom work in India. The change affects the consulting arm, which commenters compared to India-based outsourcing firms such as TCS and Infosys. One commenter speculated that IBM may shift toward L-1 visas, which carry no filing fees and are tied to a specific employer, though the source does not confirm this plan.

hackernews · duhast · Dec 30, 17:52 · [Discussion](https://news.ycombinator.com/item?id=51121758)

**「Why it matters」** H-1B visas allow U.S. employers to temporarily employ foreign workers in specialty occupations, while L-1 visas are used for intracompany transfers and are employer-specific. Commenters noted that U.S. rules were intended to prevent companies from hiring H-1B workers after layoffs, but that companies have historically found loopholes in the rule's wording. The abruptness of visa policy changes was a recurring concern, with one commenter describing how small interpretive changes disrupted internships and travel plans for immigrant workers.

**「Who is affected」** Current and prospective IBM Consulting employees who rely on H-1B sponsorship or renewals face uncertainty about their visa status and ability to remain in or work in the United States. If IBM shifts to L-1 visas as speculated, affected workers would face stricter employer ties and reduced job mobility. The change may also pressure other large consulting firms to reconsider their visa sponsorship practices.

**「Community reaction」** Commenters debated whether the policy reflects a genuine shift in hiring strategy or a loophole-driven response to existing rules. One commenter argued that companies exploit wording gaps in layoff-related hiring restrictions, while another emphasized that the U.S. immigration system's unpredictability harms immigrant workers most when changes arrive through small bureaucratic memos rather than public executive orders. A third commenter shared a personal account of a family forced to leave the country abruptly after a visa change.

**Tags**: `#immigration policy`, `#tech industry`, `#workforce`, `#H-1B visa`, `#IBM`

---

<a id="item-tech-news-11"></a>
### [Helen Toner demands clarity on Google Gemini model weight theft](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

Helen Toner criticized Google's vague announcement about an unauthorized exfiltration from a testing environment, saying that if Google's model weights were not stolen, the company should make that clear immediately. She noted that the current announcement makes it sound like the weights might have been taken, which would be the first known case of this happening to a leading AI company. The incident involved a cyber intrusion on December 24 and 25, 2026, into a standalone cloud testing environment hosting Gemini models.

rss · Simon Willison · Dec 30, 12:44

**「Context」** Google published a blog post titled "Unauthorized exfiltration from a testing environment" describing a cyber intrusion that occurred on December 24 and 25, 2026, into a standalone cloud testing environment hosting Gemini models. Google stated there were no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. However, reporting indicates that copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Carbon — were taken during the intrusion.

**「Why it matters」** If model weights were indeed stolen from a leading AI company, this would represent an unprecedented breach of AI intellectual property with potential implications for competitive advantage and AI security practices across the industry. Toner's call for immediate clarification underscores the tension between Google's reassurances about no model tampering and the ambiguity surrounding whether the exfiltrated code included model weights, leaving affected stakeholders without a clear picture of the scope of the incident.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>
<li><a href="https://steamdb.com/en/ai/google-gemini-4-code-stolen">Hacker copied code of Gemini 4 Hydrogen and Carbon, Google says...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#model weights`, `#Google Gemini`, `#AI ethics`, `#AI industry`

---

<a id="item-tech-news-12"></a>
### [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5, an image generation and editing model supporting text-to-image, image-to-image, and multi-round editing. The model can reference up to 10 images, natively outputs RGBA transparent images, and supports rendering in dozens of languages. Qwen claims pixel-level consistency across more than 100 edits. Pricing is $0.008 per input image \(same for 1K and 2K\), $0.012 per 1K output image, and $0.024 per 2K output image. The source is a short Telegram summary without benchmarks or independent verification.

telegram · zaihuapd · Dec 30, 09:56

**「Context」** Qwen is Alibaba's AI model family, and this release extends its image generation capabilities. The model's multi-round editing and reference-image features position it for iterative design workflows where consistency across successive edits is critical.

**「Developer Considerations」** Developers evaluating image generation APIs can compare Qwen-Image-3.5's per-image pricing directly against competitors. The RGBA output and multi-reference-image support may reduce post-processing steps for workflows requiring transparency and style consistency. However, the pixel-level consistency claim over 100+ edits is a vendor assertion not independently verified in the source material.

**Tags**: `#image generation`, `#AI models`, `#Qwen`, `#image editing`, `#API pricing`

---

<a id="item-tech-news-13"></a>
### [Xiaomi releases Robotics-2 embodied AI model with 20-hour factory operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi released Xiaomi-Robotics-2, an embodied AI model for real-world robot tasks, claiming it is China's first such model that is ready to use out of the box in real scenarios. The company reports 78.1% average task progress and 54.2% success rate across 48 open-task evaluations, and says the model drove two robots to autonomously fold 3,294 material boxes over 20 hours at a Xiaomi automotive factory workstation. Xiaomi plans to open-source the model and provide API services, and claims it achieves the previous generation's full-data performance using one-fifth of the fine-tuning data.

telegram · zaihuapd · Dec 30, 11:40

**「Context」** Embodied AI models are designed to let robots perceive and act in physical environments rather than only process text or images, and Xiaomi's announcement follows its earlier generation of the Robotics model line. The reported results are vendor claims from a Sina Finance report and have not been independently verified; no method details or complete benchmark data were provided.

**「What it means」** If the open-source release and API materialize, robotics software developers and industrial automation teams could gain a directly usable embodied model rather than building one from scratch. The 20-hour continuous operation and 3,294-box folding result, if independently confirmed, would demonstrate sustained real-factory reliability, but readers should treat the figures as Xiaomi's own claims until third-party evaluation is available.

**Tags**: `#具身智能`, `#机器人`, `#人工智能`, `#开源模型`, `#工业自动化`

---

<a id="item-tech-news-14"></a>
### [SpaceX engineers allegedly used Anthropic models to train Grok, access cut](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to unnamed sources cited by The New York Times, SpaceX engineers secretly used Anthropic's AI models to train xAI's Grok chatbot. After Anthropic executives raised objections, SpaceX cut off employee access to Anthropic models and halted a Grok training project involving hundreds of employees. Tesla engineers' access was also cut during the same period; Tesla access was later restored, and some SpaceX engineers regained access, but those involved in Grok training were permanently cut off.

telegram · zaihuapd · Dec 30, 15:59

**「Why it matters」** Grok is the chatbot developed by Elon Musk's AI company xAI, and Anthropic is a competing AI lab whose models are typically accessed under enterprise terms of service. The incident centers on alleged unauthorized use of a competitor's models to train a rival product, raising questions about model provenance and enterprise AI access controls.

**「Who is affected」** SpaceX engineers involved in Grok training face permanent loss of access to Anthropic models, while Tesla engineers and other SpaceX staff had their access restored. The episode highlights the risk for organizations using third-party AI models under enterprise agreements that such access can be revoked if usage terms are violated.

**Tags**: `#artificial intelligence`, `#machine learning`, `#technology industry`, `#AI governance`, `#open source and licensing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed officials signal more rate hikes, with some open to larger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials at their Dec. 8-9 meeting said further interest rate hikes are likely needed, with some open to a 50-basis-point move if inflation fails to make convincing progress toward the 2% target. The committee unanimously raised the federal funds rate to 4%-4.25% and raised its estimate of the neutral rate to 3.4%, 0.2 percentage point above the September forecast.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The minutes show officials attributed persistent inflation—running above the 2% target for nearly six years—to data-center input demand, elevated energy prices, and tariff pass-through costs, while also noting that financial conditions had tightened but were not restraining aggregate demand.

**「Impact」** Markets are pricing a high probability of another quarter-point hike at the Jan. 26-27 meeting and a strong likelihood of a final hike later in 2027 before the Fed pauses, while a few officials warned that sufficiently restrictive policy could soften labor market conditions.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#Economic Outlook`

---

<a id="item-finance-news-2"></a>
### [Sri Lanka to launch first commercial autonomous air taxi tourism](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 8.0/10

Sri Lanka issued Chinese company Ehang the first overseas air operator certificate for autonomous air taxis, with six eVTOLs expected to begin sightseeing flights around Sigiriya by the end of June. Ehang had planned to start carrying tourists in China by the end of June 2025 but has yet to begin those operations, and its U.S.-listed shares have fallen about 80% in 2026 after the company withdrew its 2026 revenue guidance.

rss · CNBC Finance · Dec 30, 23:13

**「Background」** Ehang received an airworthiness certificate in China last year and had planned to begin carrying tourists there by the end of June 2025, but more than a year later those operations have not started, according to CFO Conor Yang, who cited a regional drone ban after a human pilot crashed into a Beijing skyscraper earlier this year.

**「Impact」** If the Sigiriya deployment proceeds, Sri Lanka would become the first country outside China to offer commercial autonomous air taxi tourism, potentially followed by Thailand, which Ehang's CFO expects to allow commercial use next.

**Tags**: `#eVTOL`, `#aviation regulation`, `#Sri Lanka tourism`, `#Ehang`, `#commercial technology deployment`

---

<a id="item-finance-news-3"></a>
### [China's market regulator issues ten rules on food-delivery platform subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China's State Administration for Market Regulation on December 30 released ten rules governing food-delivery platform subsidies, banning platforms from forcing or indirectly forcing merchants to join subsidy programs or from making merchants and delivery riders bear subsidy costs. Platforms must also publish subsidy rules—including amounts, types and start and end dates—at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator said platforms' competition through subsidies, price cuts and traffic control harms merchants, riders and consumers and fuels irrational competition, so the rules also bar long-term, large subsidies that exclude or restrict competition and prohibit using capital advantages for monopoly or unfair competition.

**Tags**: `#市场监管`, `#外卖平台`, `#平台经济`, `#反垄断`, `#消费者权益`

---

<a id="item-finance-news-4"></a>
### [Prediction market traders split on Fed rate outlook for 2027](https://www.cnbc.com/2026/12/30/prediction-market-traders-are-split-on-rate-outlook-for-2027.html) ⭐️ 7.0/10

Prediction-market traders are divided over whether the Federal Reserve will raise rates once, twice, or three times in 2027, with Kalshi showing just under one-in-three odds for exactly two hikes. The Fed raised rates at its September and December 2026 meetings, lifting its federal funds target range by a total of 50 basis points to 4% to 4.25%.

rss · CNBC Finance · Dec 30, 19:47

**「Background」** Inflation remains well above the Fed's 2% target, with November's personal consumption expenditures price index growing at an annual rate of 3.8%, and the Fed's December meeting minutes said almost all participants judged further rate increases would likely be appropriate.

**Tags**: `#Federal Reserve`, `#interest rates`, `#prediction markets`, `#inflation`, `#monetary policy`

---

<a id="item-finance-news-5"></a>
### [Taobao Flash Purchase and Meituan each fined RMB 2 million over merchant-rights violations](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

China's Shanghai and Beijing market regulators fined Taobao Flash Purchase and Meituan RMB 2 million each for taking over merchants' core operating rights without consultation and failing to address complaints about forced participation in promotional programs.

telegram · zaihuapd · Dec 30, 09:01

**「Why it matters」** Both platforms run promotional programs—Taobao Flash Purchase's 'Bao Pin Tuan' and Meituan's 'Pin Hao Fan'—that merchants are expected to join voluntarily, but regulators found the companies unilaterally controlled product listings and pricing or left forced sign-ups unresolved.

**Tags**: `#platform regulation`, `#food delivery`, `#consumer protection`, `#merchant rights`, `#China`

---

<a id="item-finance-news-6"></a>
### [Chinese regulators urge BYD, Seres and others to shorten supplier payment cycles](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's Ministry of Industry and Information Technology and the State Administration for Market Regulation sent third-party experts to BYD, Seres, SAIC, Sunwoda and CALB to inspect payment terms and push compliance with the Regulation on Ensuring Payment to Small and Medium-sized Enterprises. Regulators said they will establish a routine supervision mechanism and publish evaluation results under a “company reporting, task-force verification, expert review, public release” process.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The regulation cited by regulators requires larger enterprises to pay small and medium-sized suppliers promptly, addressing long payment cycles that can strain suppliers' cash flow.

**Tags**: `#Chinese industrial policy`, `#automotive supply chain`, `#regulatory supervision`, `#corporate payment terms`, `#battery manufacturing`

---

<a id="item-finance-news-7"></a>
### [Samsung reportedly seeks 30% mobile DRAM price increase from Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

Samsung has reportedly asked Apple for a roughly 30% increase in mobile DRAM prices, and first-quarter 2027 mobile DRAM contract prices could rise as much as 21% quarter-on-quarter, according to Seoul Economic Daily.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** Memory makers are shifting production capacity toward HBM and server DDR5, tightening mobile DRAM supply, while general-purpose NAND faces oversupply.

**「Impact」** The reported increase would mainly raise memory procurement costs for smartphone and consumer-device makers, with Apple reportedly accepting Samsung's roughly 30% request and SK Hynix customers also inclined to accept higher prices.

**Tags**: `#memory prices`, `#semiconductors`, `#supply chain`, `#technology industry`, `#consumer electronics`

---
{% endraw %}
