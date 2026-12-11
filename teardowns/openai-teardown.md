# 🔍 Product Teardown: OpenAI

> OpenAI sells intelligence by the token, the seat, and the subscription, and it now also sells ad impressions. Its next bet is to sell it as an object you keep on the kitchen counter. The donut-shaped speaker isn't really a gadget play: it's OpenAI's attempt to own a distribution surface that Apple and Google don't control.

**Author:** Aditya Oturkar
**Date:** 2026-12-09
**Read time:** ~14 min
**Tags:** `#ai` `#platform` `#hardware` `#business-model` `#speculative`

---

### How to read this teardown

This teardown leans forward on purpose. Much of the most interesting material about OpenAI (especially hardware) has not been announced. Every claim carries one of these labels:

| Label | Meaning |
|---|---|
| ✅ **Confirmed** | Announced by OpenAI or a partner, in a court filing, or in an official statement |
| 📰 **Reported** | Covered by credible outlets (Bloomberg, FT, CNBC) citing sources; OpenAI hasn't confirmed it |
| ⚠️ **Rumored\*** | Supply-chain chatter, single-source reports, or claims that conflict with other reports |
| 🔮 **My speculation** | My own inference as the author, with no reporting behind it |

\* *Rumored information. It may be wrong, out of date, or contradicted by later reporting.*

---

## 📌 TL;DR

OpenAI is no longer one product. It is four businesses sharing one model stack: **consumer subscriptions** (ChatGPT), **enterprise and developer** (ChatGPT Enterprise/Work, API, Codex), **advertising and commerce** (ChatGPT Ads, checkout, the Dots agent), and soon **hardware**. Revenue is growing fast, from about $13B in 2025 to a reported run rate of about $50B by September 2026. The cost base is growing faster still: more than $1T in compute commitments with Oracle, Microsoft, AMD, Broadcom, Nvidia, AWS and others.

The hardware program matters because of distribution, not margin. Today, OpenAI reaches more than 1B weekly users mostly through iOS and Android, platforms owned by Apple and Google, its two most dangerous competitors. A screenless, always-listening home device built around the Dots agent gives OpenAI a direct relationship with the user that no platform can tax, throttle or default away. The open questions are whether it can ship one (Apple's trade-secret lawsuit now sits on the critical path), who actually builds it (Luxshare or Foxconn, depending on the report), and whether a $300–$400 speaker can avoid the fate of the Humane AI Pin and the Rabbit R1.

---

## 🎯 Company Snapshot

| | |
|---|---|
| **Company** | OpenAI Group PBC, controlled by the OpenAI Foundation (nonprofit) ✅ |
| **Category** | Frontier AI lab → consumer platform → hardware |
| **Founded** | 2015 (nonprofit); capped-profit arm 2019; restructured into a public benefit corporation Oct 2025 ✅ |
| **Revenue** | ~$13.1B in 2025 📰 (Fortune, audited accounts); run rate ~$40B (Aug 2026, Bloomberg) → ~$50B (Sep 2026, FT) 📰; target ≥$70B exit run rate for 2026 📰 |
| **Users** | 900M+ weekly actives (Feb 2026) ✅; ~1.2B reported around DevDay 2026 📰 |
| **Paying consumers** | 50M+ subscribers (Feb 2026) ✅ |
| **Valuation** | $852B post-money after a $122B round (Mar 2026) ✅; a new round at ~$1.25T reportedly partly closed (Nov 2026) 📰 |
| **IPO** | Confidential S-1 filing reported (Jun 2026) ⚠️\*; listing now reportedly leaning toward 2027 📰 |
| **Consumer pricing** | Free · Go (~$8/mo, select markets) · Plus $20/mo · Pro $200/mo ✅ |
| **Key competitors** | Google (Gemini), Anthropic (Claude), Meta (Muse/Meta AI), xAI (Grok), Apple (on-device + Siri), Microsoft (Copilot, which is both a partner and a competitor) |

---

## 1. Why This Company

Most teardowns analyze a product inside a settled business model. OpenAI is unusual because it is still deciding what kind of company it is. It started as a research lab, became the fastest-growing consumer app in history, turned into an enterprise vendor and a developer platform, and in 2026 became an ad network. It is now becoming a hardware company too.

The PM question underneath all of this is **distribution**. Model quality across the frontier labs converges within months, and every lab trades the lead. What doesn't converge is where the user is when they ask the question. Google has Android, Chrome and Search. Apple has the iPhone. Meta has 3B+ people in its apps and Ray-Ban glasses on their faces. OpenAI has a brand and an app, and that app lives on someone else's operating system. The $6.5B acquisition of Jony Ive's io (✅ announced May 2025) was a bet that the next computing surface hasn't been decided yet, and that OpenAI can design one before the incumbents lock it down.

---

## 2. The Businesses: What OpenAI Actually Sells

### 2.1 Consumer: ChatGPT subscriptions
- **Tiers:** Free, Go, Plus ($20), Pro ($200) ✅
- **Scale:** 50M+ paying subscribers ✅. One estimate puts about $22B of the ~$40B August run rate in consumer subscriptions ⚠️\* (third-party estimate, not disclosed by OpenAI).
- **What's bundled:** GPT models, voice mode, image and video generation (Sora), deep research, agent mode, memory, and since late 2026 the **Dots** always-on agent for Plus and Pro users (📰 Bloomberg, Dec 2026).
- **Problem:** Conversion is roughly 4–5% of weekly users. About 95% of the audience pays nothing, and that is why ads exist.

### 2.2 Enterprise and Work: ChatGPT Enterprise / Team / Edu / "ChatGPT Work"
- Seat-based licenses sold to companies, with admin controls, connectors to company data, and no training on customer data ✅
- At the March 2026 close, OpenAI said enterprise was **>40% of revenue and on track to reach parity with consumer by end of 2026** ✅. Later reporting says enterprise revenue grew 107% in Q3 📰 and that it has now overtaken consumer 📰.

### 2.3 Developers: API and Codex
- **API:** usage-based token pricing. This is the "intelligence utility" that startups and enterprises build on ✅
- **Codex:** the coding agent (CLI, IDE, cloud). It reportedly passed 5M weekly users by mid-2026 📰, and ChatGPT Work plus Codex together reportedly reached 35M+ weekly users at DevDay 2026 📰. Coding is the clearest enterprise use case in AI, so it is the most direct contest with Anthropic and Google.

### 2.4 Advertising
- ChatGPT Ads reached a **$1B annualized run rate in under 200 days** (✅ OpenAI, Aug 31 2026). One source reports $3B by December ⚠️\* (single source, unverified).
- Ads mostly monetize free and Go users, so the 95% non-payer problem becomes a revenue line.

### 2.5 Commerce and agents
- **Instant Checkout** and the **Agentic Commerce Protocol** (with Stripe; Etsy and Shopify merchants) launched in Sep 2025 ✅. They let users buy inside ChatGPT, and OpenAI takes a merchant fee.
- **ChatGPT Wallet + Dots:** the Dots agent can buy things on the user's behalf after the user approves each purchase. It is available to US Plus/Pro users and expanding to Europe 📰.
- 🔮 *My speculation:* commerce is the business that the hardware device is really designed to grow. A device that sits in your home and hears "we're out of coffee" is a checkout button that never closes.

### 2.6 Hardware (pre-revenue)
Covered in detail in Section 5.

### Revenue mix at a glance

| Business | Monetization | Status | Rough scale (2026) |
|---|---|---|---|
| Consumer subscriptions | Monthly subscriptions | ✅ Mature | Largest single line; ~50% of revenue and falling 📰 |
| Enterprise / Work | Per-seat licenses | ✅ Fastest-growing | Near parity with consumer 📰 |
| API + Codex | Usage (tokens) + seats | ✅ Mature | Not broken out publicly |
| Ads | Auction / CPM | ✅ Launched 2026 | $1B+ run rate ✅ |
| Commerce | Merchant fees | ✅ Early | Not disclosed |
| Hardware | Device sales (+ subscription?) | ⚠️\* Unreleased | $0 today |

---

## 3. Partnerships: Who OpenAI Depends On

OpenAI's partnerships fall into three groups. **Capital** keeps it funded, **compute** keeps the models running, and **distribution and content** keep users coming in. The striking pattern of 2025–26 is deliberate de-concentration: OpenAI has spent two years making sure no single partner, especially Microsoft, can hold it hostage.

### 3.1 Capital and compute

| Partner | What the deal is | Status |
|---|---|---|
| **Microsoft** | Largest early investor (~27% stake after the Oct 2025 recapitalization ✅). Deal revised Apr 2026: IP license through 2032, now **non-exclusive**; OpenAI can serve customers on other clouds, though products generally launch first on Azure 📰 | ✅ / 📰 |
| **SoftBank** | Co-led the 2025 and 2026 mega-rounds; Stargate co-founder. Cumulative stake reportedly ~13% ⚠️\* | ✅ (rounds) / ⚠️\* (stake) |
| **Oracle** | ~$300B compute contract over ~5 years 📰; anchor builder of Stargate (Abilene, TX) | 📰 |
| **Stargate** (OpenAI + SoftBank + Oracle + MGX) | $500B US data-center JV announced Jan 2025 ✅. Only Abilene is partly operational per Epoch AI (Apr 2026) 📰; Stargate UK reportedly paused 📰 | ✅ / 📰 |
| **Nvidia** | Letter of intent (Sep 2025) for up to $100B tied to 10 GW ✅. The full $100B reportedly never materialized; Nvidia put $30B into the Feb/Mar 2026 round 📰 | ✅ / 📰 |
| **AMD** | 6 GW of Instinct GPUs; warrant for up to 160M AMD shares at $0.01 ✅ | ✅ |
| **Broadcom** | Custom OpenAI-designed inference chips, 10 GW, deployments from H2 2026 ✅. Filings suggest only a term sheet is signed ⚠️\* | ✅ / ⚠️\* |
| **Amazon / AWS** | $38B compute deal (Nov 2025) ✅; Amazon reportedly committed $50B in the Mar 2026 round 📰 | ✅ / 📰 |

**PM read:** OpenAI has bought optionality, so no single chip or cloud vendor can squeeze it. The cost is roughly 26 GW of reported commitments that only make sense if revenue keeps compounding at 2–3x a year. Every business in Section 2 exists to feed that compute bill.

### 3.2 Distribution and content
- **Apple:** ChatGPT has been integrated into Siri and Apple Intelligence since iOS 18.2 ✅. The relationship has since turned hostile: Apple sued OpenAI over hardware trade secrets in July 2026 (see Section 5.6) ✅.
- **Commerce partners:** Stripe, Shopify, Etsy (✅ Agentic Commerce Protocol), Korean retail and travel platforms at the Dots pop-up in Seoul 📰
- **Content licensing:** News Corp, Axel Springer, AP, the FT and others license archives in exchange for attribution in ChatGPT ✅
- **Hardware partners:** LoveFrom (Ive's studio, design) ✅; contract manufacturer disputed ⚠️\* (Section 5.3)

---

## 4. Target Users & Segments

| Segment | Primary JTBD | Monetized by |
|---|---|---|
| **Casual free users** (~95% of WAU) | "Answer this, write this, help me think" | Ads, Go tier, commerce |
| **Prosumers / Plus & Pro** | "Be my research assistant, tutor, and agent" | Subscription, Dots, Wallet |
| **Knowledge-work teams** | "Make my org faster without leaking data" | Enterprise seats |
| **Developers** | "Give me reliable intelligence I can build on" / "write my code" | API tokens, Codex |
| **Households (future)** ⚠️\* | "An assistant that's just *there*: no phone, no app, no screen" | Device + subscription 🔮 |

The last row is the hardware thesis. It targets a segment ChatGPT can't reach well today: moments when your hands are busy or your phone is in another room, and people for whom an app is too much friction.

---

## 5. 🔮 The Future: OpenAI's Hardware Device

This is the core of the teardown.

### 5.1 What we know about the program

| Fact | Status |
|---|---|
| OpenAI acquired io (Jony Ive, ex-Apple designers) for ~$6.5B in an all-stock deal | ✅ Confirmed (May 2025) |
| Jony Ive / LoveFrom lead design across OpenAI, including hardware | ✅ Confirmed |
| Altman and Ive said working prototypes exist and a reveal would come "in less than two years" | ✅ Confirmed (Nov 2025, Emerson Collective interview) |
| First device **will not ship to customers before end of Feb 2027** | ✅ Confirmed (Feb 2026 court filing) |
| The device **will not be branded "io"** (trademark dispute with iyO) | ✅ Confirmed (same filing) |
| Evans Hankey (ex-Apple head of industrial design) leads development of the first device | 📰 Reported |

### 5.2 What the device is (the "donut")

According to Bloomberg's Mark Gurman (Aug and Dec 2026) and supply-chain reporting:

- **Form factor:** a **screenless, donut-shaped smart speaker** about the size of a hockey puck 📰. It is portable, with a battery, so it is not tied to the wall ⚠️\*.
- **Sensors:** camera, microphones, lights, and **parts that move on their own** 📰, designed to feel present or "alive" rather than like an appliance.
- **Software:** built around **Dots**, ChatGPT's always-on agent 📰 (Gurman, Dec 6 2026). This mirrors how Meta built its Charm device around its Muse agent.
- **Usage model:** meant to be talked to throughout the day, the way people use ChatGPT voice mode 📰
- **Price:** **$300–$400** ⚠️\* (Bloomberg). Other reports say $200–$300 ⚠️\*.
- **Launch window:** 2027 📰. Earliest is Feb 2027 per the court filing. Some Chinese supply-chain reports claimed shipments by end of 2026 ⚠️\*, which now looks unlikely.

**Not a phone or wearable first.** Altman and Ive have publicly described a "third core device" that sits beside the laptop and phone, aware of its context but not a screen to stare at ✅ (framing confirmed; form factor 📰).

### 5.3 Who is manufacturing it? ⚠️\*

*All manufacturing details below are rumored. OpenAI, Luxshare and Foxconn have not officially confirmed any assembly arrangement.*

| Report | Claim | Date |
|---|---|---|
| Chinese supply-chain media (incl. National Business Daily) | **Luxshare Precision** is the *exclusive* final assembler and supplies core components ⚠️\* | 2025; repeated mid-2026 |
| TrendForce / The Information | Order **moved from Luxshare to Foxconn**, with production in **Vietnam or the US**, because OpenAI doesn't want the device made in mainland China ⚠️\* | Jan 2026 |
| Luxshare | Publicly "clarified" (pushed back on) the shift report ⚠️\* | Early 2026 |
| Various | **Goertek** in talks to supply speaker/acoustic modules ⚠️\* | 2025–26 |
| OpenAI countersuit | Alleges Apple is "coercing and threatening" suppliers that work with OpenAI on hardware ✅ (the allegation is confirmed as filed; its truth is not) | Nov 2026 |

**🔮 My read:** Both stories can be true. Luxshare likely did early engineering and prototype builds in China, which is normal for Apple-trained teams, and Luxshare is a top Apple assembler. Mass production then likely shifted, at least in part, to Foxconn in Vietnam or the US. That reduces tariff and geopolitical exposure, and it gives the "designed in California, built outside China" story OpenAI needs while it courts US policymakers for Stargate. OpenAI's countersuit claim that Apple is pressuring suppliers adds weight to this: if Apple's assemblers are the only ones able to build Ive-grade hardware, Apple has real leverage over OpenAI's supply chain.

### 5.4 How it's being built: the org and the stack

- **Design:** LoveFrom + the io team (former Apple industrial design, hardware engineering and supply-chain staff) ✅
- **Silicon:** No custom chip has been confirmed for the speaker. A 2nm custom chip is rumored for later earbuds ⚠️\*. 🔮 For v1, expect an off-the-shelf mobile SoC handling wake word, voice activity and camera pre-processing on the device, with the reasoning done in the cloud.
- **Compute model:** 🔮 Almost all intelligence runs in the cloud on the Stargate/Azure/Oracle footprint. The device mostly gathers context. That is exactly why the 26 GW buildout and the device strategy are one strategy, not two.
- **Software:** Dots + ChatGPT memory + Wallet 📰. 🔮 The device most likely runs a thin, custom OS with no third-party app store at launch.

### 5.5 How will OpenAI sell it? 🔮⚠️\*

*No reporting yet covers the go-to-market. Everything in this section is my own speculation unless marked otherwise.*

| Lever | Most likely approach | Why |
|---|---|---|
| **Channel** | 🔮 Direct-to-consumer first (openai.com, ordered inside the ChatGPT app), then select premium retail (Best Buy, possibly Apple-style showrooms or pop-ups) | OpenAI already has 1B+ weekly users to market to for free. The Dots pop-up in Seoul (📰 Dec 2026) shows it is already experimenting with physical retail. |
| **Pricing** | 🔮 Hardware at $300–$400 (⚠️\* reported), with full capability requiring **ChatGPT Plus** | Dots is already gated to Plus/Pro 📰, so the device becomes a reason to subscribe and churn drops |
| **Bundle** | 🔮 A higher annual "ChatGPT Plus + device" bundle, or a device discount on annual Pro | This copies the Whoop and Peloton playbook: subsidize hardware, earn on the subscription |
| **Geography** | 🔮 US first, then EU (Dots is just reaching Europe 📰), with Korea and Japan as early international markets | Privacy rules (GDPR, the EU AI Act) make an always-on camera device harder to launch in the EU |
| **Launch moment** | 🔮 A dedicated OpenAI hardware event in H1 2027, separate from DevDay | Ive-era Apple playbook; it also keeps the story separate from the Apple trial (Jul 2027) |
| **Volume** | Analyst Ming-Chi Kuo estimates ~30M units across the full lineup for 2027–28 ⚠️\* | Aggressive. 🔮 I'd plan for 2–5M speakers in year one. |

**🔮 The real business model:** The device is unlikely to be the profit center. Like Amazon's Echo, it's a funnel into recurring revenue: subscriptions (Dots needs Plus), commerce (Wallet takes a cut of every reorder) and, eventually, contextual ads or sponsored suggestions. The difference from Echo is that Alexa never had a model good enough to make voice commerce work, and OpenAI might.

### 5.6 The blocker: Apple v. OpenAI ✅

| Date | Event |
|---|---|
| Jul 2026 | Apple sues OpenAI, io Products and two former Apple employees under the Defend Trade Secrets Act ✅ |
| Oct 14 2026 | Judge says he is "highly likely" to grant a preliminary injunction. OpenAI voluntarily agrees to stop using the disputed information and to preserve devices belonging to 14 employees ✅ |
| Late 2026 | Apple's amended complaint alleges **481** trade secrets taken (up from 104) ✅ |
| Nov 2026 | OpenAI countersues, alleging Apple took OpenAI secrets and pressured hardware suppliers ✅ |
| **Jul 19 2027** | **Trial date** ✅ |

**PM read:** This is the single biggest schedule risk. A loss at trial, or a stricter injunction, could force a redesign of whatever touches the disputed information. 🔮 OpenAI will likely try to ship before July 2027 so the product exists before a verdict. That argues for a launch in roughly March–June 2027.

### 5.7 The rest of the rumored lineup ⚠️\*

| Device | Codename | Rumored timing | Status |
|---|---|---|---|
| Donut speaker | — | 2027 | 📰 Reported |
| Earbuds | "Sweetpea" (also reported as "Dime") | Was Sep 2026; not shipped | ⚠️\* Rumored, slipped |
| Smart pen | "Gumdrop" | 2027 | ⚠️\* Rumored |
| Smart lamp | — | Prototype only; launch undecided | ⚠️\* Rumored |
| Smart glasses | — | 2028 | ⚠️\* Rumored |
| Smartphone (custom chip) | — | Mass production 2028 (Kuo) | ⚠️\* Rumored |
| Codex macro pad (developer accessory) | — | Possibly first to ship | ⚠️\* Single source |

🔮 Taken together, this looks like a **family of devices**, each a different window onto the same agent (Dots) and memory: the home (speaker, lamp), the body (earbuds, glasses), work (pen, macro pad), and eventually the pocket (phone). That is the Apple ecosystem playbook, run by a team of ex-Apple designers, aimed at Apple.

---

## 6. Competitive Positioning

| | **OpenAI** | **Google** | **Apple** | **Meta** | **Anthropic** |
|---|---|---|---|---|---|
| Frontier model | ✅ Strong | ✅ Strong | ❌ Behind (licenses Gemini/ChatGPT) | ⚠️ Mid | ✅ Strong |
| Owns an OS | ❌ | ✅ Android | ✅ iOS | ❌ (glasses OS) | ❌ |
| Consumer scale | ✅ 1B+ WAU | ✅ Billions | ✅ 2B+ devices | ✅ 3B+ | ⚠️ Smaller, enterprise-heavy |
| Hardware track record | ❌ None yet | ⚠️ Pixel, Nest | ✅ Best in class | ✅ Ray-Ban Meta | ❌ |
| Ambient device | ⚠️\* Speaker 2027 | ✅ Nest/Home + Gemini | ⚠️ HomePod (weak AI) | ✅ Charm + Muse 📰 | ❌ |

**Moat:** brand ("ChatGPT" is the generic term for an AI assistant), the largest consumer AI user base, and memory and context that build up over time with each user.
**Gap:** no OS, no hardware experience, and dependence on rivals' app stores.
**🔮 Biggest threat to the device:** Google. It already has Nest speakers in tens of millions of homes, and swapping Gemini into them costs it almost nothing. OpenAI must persuade people to buy a new object; Google only has to push a software update.

---

## 7. Growth Loops

1. **Usage → data → better models → more usage.** The classic loop, now weakened by licensing deals and opt-outs.
2. **Memory lock-in.** The longer you use ChatGPT, the more it knows you, and the more costly switching becomes. Dots and the device make memory **ambient**, which strengthens this loop a lot.
3. **Free → ads → Go → Plus.** Ads monetize the long tail; Dots and the device give people a reason to upgrade.
4. **Developer loop.** The API and Codex create builders who build on OpenAI, which brings enterprise deals.
5. **🔮 Device → commerce loop.** The device notices a need, Dots proposes a purchase, Wallet checks out, the merchant pays a fee, and merchants then integrate more deeply. This is the loop Alexa tried to build and couldn't.

---

## 8. What I'd Change

### 🚀 Quick wins (≤ 1 quarter)
- **Publish a device privacy charter before launch:** a physical camera shutter, an on-device wake word, and a visible "listening" light. Earn trust before the product exists.
- **Let ChatGPT users join a device waitlist now** with their existing account. It builds a demand signal and a list for launch-day direct sales.

### 🏗 Medium bets (1–4 quarters)
- **Make Dots device-agnostic first:** let it run on existing speakers (Sonos, a phone on a stand) so the habit forms before the hardware arrives.
- **Bundle pricing:** the device at cost with an annual Plus plan. Treat it as a retention tool, not a profit center.

### 🌌 Big swings (1+ year)
- **Open the device to third-party "skills" through Apps in ChatGPT / MCP**, the app-store move Alexa got wrong by building it before the AI was good enough.
- **Settle with Apple.** A licensing or cross-license deal removes the July 2027 trial risk and keeps ChatGPT inside Siri. A hardware war with Apple is one OpenAI's distribution can't yet afford.

### How I'd measure success (device)
- **North star:** weekly active households using the device 5+ days a week
- **Leading indicators:** device-driven Plus conversion and churn reduction; Dots-initiated purchases per household
- **Guardrails:** return rate below 10% (Humane's return rate reportedly exceeded its sales at one point); privacy complaints; accidental-purchase rate

---

## 9. Open Questions

- **Manufacturer:** Luxshare, Foxconn, or both (prototype vs. mass production)? ⚠️\*
- **Subscription required?** Will the device work at all without Plus?
- **Unit economics:** Every spoken interaction costs cloud inference. Can a $20/month subscriber who talks to a speaker all day be profitable?
- **Legal:** Does the July 2027 trial force a redesign or a delay?
- **Profitability:** At $70B+ revenue against ~26 GW of compute commitments, when does OpenAI become free-cash-flow positive, and does the IPO depend on the answer?
- **Microsoft:** Now that exclusivity is gone, is Microsoft (with Copilot) more a partner or more a competitor in consumer?

---

## 10. Lessons for Builders

1. **Own the surface, or someone else taxes you.** OpenAI's hardware push is a distribution decision dressed up as a design decision.
2. **Hardware is a subscription retention tool.** Price the object to drive the recurring relationship, not the gross margin.
3. **Deliberately reduce dependence on any one partner.** OpenAI spent two years turning "Microsoft-dependent" into "everyone-dependent," which is leverage.
4. **Monetize the 95%.** Ads and commerce turned free users from a cost into revenue in under 200 days.
5. **Prior failures don't kill a category; bad timing does.** Humane and Rabbit shipped before the models were good enough. OpenAI's bet is that the model is now good enough and the form factor is the missing piece.

---

## 📚 Sources

**Hardware device**
- [Bloomberg via MLQ: OpenAI's first device built around Dots agents (Gurman)](https://mlq.ai/news/openais-first-device-will-be-built-around-its-dots-agents-gurman-says/)
- [The Next Web: OpenAI's first Jony Ive device is a screen-free speaker](https://thenextweb.com/news/openai-jony-ive-smart-speaker-io-hardware)
- [9to5Mac: Jony Ive's AI hardware delayed to 2027, won't be called io](https://9to5mac.com/2026/02/10/jony-ives-ai-hardware-is-delayed-to-2027-and-wont-be-called-io/)
- [CNBC: OpenAI has first hardware prototypes, reveal in 2 years or less](https://www.cnbc.com/2025/11/24/openai-hardware-jony-ive-sam-altman-emerson-collective.html)
- [Dapta: OpenAI's first gadget is a screenless donut](https://dapta.ai/blog-posts/ai-news-openai-donut-speaker/)
- [Data Phoenix: OpenAI's first hardware reportedly a Jony Ive speaker](https://dataphoenix.info/news/openai-jony-ive-smart-speaker)
- [Tom's Guide: All 5 rumored OpenAI devices](https://www.tomsguide.com/ai/openai-hardware-rumors-heres-all-5-reportedly-devices-on-the-way)
- [WinBuzzer: Five-device roadmap, Sweetpea earbuds](https://winbuzzer.com/2026/01/21/openai-charts-five-device-hardware-roadmap-with-sweetpea-earbuds-launching-september-2026-xcxwbn/)
- [36Kr: OpenAI phone set for mass production in 2028](https://eu.36kr.com/en/p/3784515192577284)

**Manufacturing (rumored)**
- [TrendForce: OpenAI shifts first hardware order from Luxshare to Foxconn](https://www.trendforce.com/news/2026/01/02/news-openai-reportedly-shifts-first-ai-hardware-order-from-chinas-luxshare-to-foxconn/)
- [AIBase: Luxshare exclusive manufacturer of donut device](https://news.aibase.com/news/32390)
- [Longbridge: Luxshare to handle full-unit manufacturing](https://longbridge.com/en/news/306099906)
- [iClarified: OpenAI taps Foxconn, drops Chinese supplier](https://www.iclarified.com/99524/openai-taps-foxconn-to-build-jony-ives-ai-device-drops-chinese-supplier-report)

**Legal**
- [JURIST: Apple challenges OpenAI's hardware push](https://www.jurist.org/news/2026/07/apple-challenges-openais-hardware-push-in-trade-secret-lawsuit/)
- [Yahoo Finance: Apple claims 481 trade secrets](https://finance.yahoo.com/technology/ai/articles/apple-lawsuit-claims-openai-stole-123000613.html)
- [AppleInsider: OpenAI countersues Apple](https://appleinsider.com/articles/26/11/27/openai-counter-sues-apple-over-trade-secret-theft)
- [TensorFeed: The io device now runs on a court clock](https://tensorfeed.ai/originals/apple-openai-injunction-io-court-clock)

**Business, revenue and funding**
- [Bloomberg: OpenAI valued at $852B after $122B round](https://www.bloomberg.com/news/articles/2026-03-31/openai-valued-at-852-billion-after-completing-122-billion-round)
- [CNBC: OpenAI closes $122B round as IPO anticipation builds](https://www.cnbc.com/2026/03/31/openai-funding-round-ipo.html)
- [Sacra: OpenAI revenue, valuation & funding](https://sacra.com/c/openai/)
- [Unite.AI: Enterprise revenue overtakes consumer](https://www.unite.ai/openai-tells-investors-enterprise-revenue-has-overtaken-its-chatgpt-consumer-business/)
- [Bloomberg: OpenAI rolls out always-on agent Dots to more users](https://www.bloomberg.com/news/articles/2026-12-02/openai-rolls-out-its-always-on-agent-dots-to-more-users)
- [Chip Dispatch: Dots pop-up in Seoul](https://chipdispatch.com/articles/openai-opens-first-pop-up-for-chatgpts-dots-agent-in-seoul)

**Partnerships and compute**
- [Wikipedia: Stargate LLC](https://en.wikipedia.org/wiki/Stargate_LLC)
- [Fierce Network: Encyclopedia of AI deals](https://www.fierce-network.com/cloud/fierce-networks-encyclopedia-ai-deals)
- [StockTitan: OpenAI's signed supplier contracts](https://www.stocktitan.net/articles/openai-suppliers-nvidia-amd-broadcom-contracts-december-2026)
- [AI Wiki: Nvidia–OpenAI partnership](https://aiwiki.ai/wiki/nvidia_openai_partnership)

---

<sub>This teardown is independent analysis. OpenAI, ChatGPT, Codex, Sora and Dots are trademarks of OpenAI. Items marked ⚠️\* are rumored and unconfirmed, items marked 🔮 are the author's speculation, and several figures come from secondary sources that conflict with one another. Information is current as of 2026-12-09.</sub>
