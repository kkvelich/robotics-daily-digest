---
layout: post
title: "Weekly Robotics Brief — 2026-11-30"
date: 2026-11-30
tags: [products, humanoids, silicon, china, policy, conferences]
---

# Weekly Robotics Brief — Week of 2026-11-30

> **Coverage window:** 2026-11-23 through 2026-11-30 (US Thanksgiving week — lighter news cadence)

## TL;DR

- **Samsung** presents first humanoid prototype to board; CES 2027 public debut confirmed — two variants (HR factory/HE consumer) reportedly in development (Nov 29–30)
- **XPeng** unveils production-ready IRON at AI Day Guangzhou; 3× Turing AI chips, 76 DoF, automated line at 1 unit per 2.5 min; mass production January 2027, targeting "tens of thousands" in 2027 (Nov 25)
- **Bosch Rexroth** demos RoXi mobile humanoid + iXi AI agent at SPS 2026 Nuremberg (Nov 24–26) — first major European industrial humanoid platform show
- **EU Commission** drops new industrial AI blueprint; Machinery Regulation (Jan 20, 2027) is now the nearest hard deadline for robot OEMs, not the AI Act
- **China rare earth** US-specific gallium/germanium/antimony/graphite suspension expired Nov 27; heavy-rare-earth (dysprosium, terbium) export licensing regime remains permanently in force

---

## 1. Funding & M&A

*Nothing material this week.* Several significant rounds from earlier in November closed outside this 7-day window: Genesis AI $500M Series A (Nov 17), Agile Robots $500M Series F at $8.5B valuation led by SoftBank/NVIDIA (Nov 12), Path Robotics $300M Series E at $2.45B (Nov 10), and Rockwell Automation's definitive agreement to acquire AGILOX AMR maker (Nov 18).

---

## 2. Product Launches & Demos

### XPeng IRON — Production-Ready Reveal
- **Event:** XPeng AI Day, Guangzhou, Nov 25, 2026
- **Specs:** 76 degrees of freedom; 21-DoF dexterous hand with 1,500+ tactile sensing points; powered by three proprietary Turing AI chips
- **Production:** Automated line at XPeng's Guangzhou facility capable of one IRON every 2.5 minutes at full capacity
- **Roadmap:** Mass production January 2027; store-assistant trials in XPeng showrooms Q1 2027; sales target "tens of thousands" of units in 2027 (Bloomberg via Mezha)
- **Silicon note:** Three "Turing" AI chips (XPeng proprietary, specs not publicly detailed) — no third-party edge silicon confirmed in this platform
- Sources: [Digitimes Nov 26 (date via search index)](https://www.digitimes.com/news/a20261126PD200/xpeng-humanoid-robot-production-2026.html) · [R&A News Nov 27](https://roboticsandautomationnews.com/2026/11/27/the-iron-age-xpeng-prepares-for-mass-production-of-its-humanoid-robot/107831/) · [CNBC Nov 26](https://www.cnbc.com/2026/11/26/china-ev-xpeng-humanoid-robots-household-chores.html)

### Samsung — First Humanoid Prototype Confirmed for CES 2027 *(rumored — Samsung has not officially confirmed)*
- **Status:** Prototype reportedly presented to Samsung board Nov 29; Bloomberg broke the story Nov 30
- **Variants reported:** HR (factory/logistics bipedal) and HE (consumer, with "electronic skin")
- **Timeline:** Factory trials planned for H2 2027; no pricing or specs disclosed
- **Organization:** RX (Robotics eXperience) Business Promotion Office, established July 2026
- **Silicon:** Not disclosed; Samsung Exynos and in-house NPU are obvious candidates but unconfirmed
- Sources: [Bloomberg Nov 30](https://www.bloomberg.com/news/articles/2026-11-30/samsung-prepares-first-humanoid-robot-reveal-for-ces-in-january) · [Digitimes Nov 30](https://digitimes.com/news/a20261130VL211/samsung-humanoid-robot-production-2027.html) · [Free Malaysia Today Nov 29](https://freemalaysiatoday.com/category/business/2026/11/29/samsung-electronics-gears-up-for-debut-of-its-first-humanoid-robot)

### Bosch Rexroth RoXi — SPS 2026 Demo (Nov 24–26, Nuremberg)
- Mobile humanoid on AMR platform shown at SPS 2026, Hall 7, Booth 450
- Companion agentic AI agent **iXi** (beta; GA early 2027) handles task orchestration on shared ctrlX automation platform
- RoXi is a showcase platform, not a shipping product; Bosch describes it as a step-by-step approach rather than a fully humanoid design
- Sources: [industrial-production.de](https://www.industrial-production.de/ki---data-analysis/industrial-automation-bosch-rexroth-combines-ai-agents-with-mobile-robotics.htm) · [pressebox.de (SPS press release)](https://www.pressebox.de/pressemitteilung/bosch-rexroth-ag/Bosch-Rexroth-zeigt-Agentic-AI-und-mobile-humanoide-Robotik-auf-der-SPS-2026/boxid/1319053) · [boschrexroth.com](https://www.boschrexroth.com/en/de/company/press/robotics-trends-37696.html)

---

## 3. Foundation Models & Software

*Nothing material this week.* Closest prior-week items: Google DeepMind Gemini Robotics 2.5 (launched Nov 10, 96% success rate in Mercedes-Benz automotive pilot with Apptronik Apollo 2); NVIDIA Isaac ROS 5.1.0 with GR00T reference architecture for Unitree G1 (released Nov 16) — both outside this 7-day window.

---

## 4. Customer Deployments

*Nothing material this week.* Closest prior-week items: GXO + Apptronik LOI for up to 1,000 Apollo humanoids over four years (Nov 12); Boston Dynamics + GlobalFoundries expanded partnership with Atlas entering semiconductor manufacturing testing in early 2027 (Nov 17–18) — both outside this window.

---

## 5. Competitive Silicon Watch  ⚠️

| Player | Development | Intel Pressure |
|---|---|---|
| **NVIDIA** | Jetson T3000/T2000 (Jul 2026) expands into mainstream robotics; GR00T 2 + Isaac Lab 3.0 at CoRL (Nov 9–12); 2M+ developers on NVIDIA robotics stack | **High** — expanding downstream into cost-sensitive designs previously anchored by Intel Core Ultra |
| **Microchip + Hailo** | Acquisition closed Sept 21; Hailo-8/10/15 edge AI accelerators now inside Microchip's MCU/FPGA portfolio; 100+ customers, 10,000+ developer community | **Medium** — directly overlaps Intel NPU in cost-sensitive embedded robotics |
| **SiMa.ai** | Palette 3.0 (Nov 17): 3.5× faster text-gen on Modalix MLSoC; targets drones/robots/industrial; Apache 2.0 open-source core | **Low-Medium** — physical-AI-specific silicon niche |
| **Intel** | Core Ultra Series 3 at 130+ edge-robotics design engagements; OpenVINO Physical AI framework in GA (2H 2026); HyperFRAME year-in-review Nov 27 confirms positioning | **Defending** — design pipeline is real but lags NVIDIA ecosystem scale by ~15× |
| **Qualcomm** | RB5 platform (15 TOPS, 5–15W) active in 5G robotics | Moderate |

**⚠️ Key Intel pressure flag:** NVIDIA is now explicitly targeting mainstream/cost-sensitive robotics (T3000/T2000 tier) that was Intel's stronghold. The Microchip-Hailo combination closes the low-power AI-inference gap from the other side. Intel's differentiated bet is OpenVINO + x86 compatibility + NPU integration — watch adoption at OEM design wins in 2027.

Sources: [NVIDIA Jetson Thor blog](https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/) · [Microchip/Hailo press release](https://ir.microchip.com/news-events/press-releases/detail/1415/microchip-technology-completes-acquisition-of-hailo) · [SiMa.ai Palette 3.0 — VentureBeat](https://venturebeat.com/ai/local-and-offline-edge-ai-gets-a-boost-as-sima-ai-launches-palette-3-0-with-3-5x-faster-text-generation-and-a-new-model-browser) · [Intel Core Ultra Series 3 for Edge AI Robotics](https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-core-ultra-series-3-for-edge-ai-robotics.html) · [HyperFRAME Intel 2026 Review Nov 27](https://hyperframeresearch.com/2026/11/27/hyperframe-year-in-review-2026-intel/)

---

## 6. China Robotics Ecosystem

### XPeng IRON + VLA 2.0
- Production-ready IRON revealed at AI Day Nov 25 (see Section 2); three proprietary Turing AI chips; XPeng VLA 2.0 spans automotive + IRON humanoid platform
- 2027 sales target: tens of thousands of units; store-assistant deployment Q1 2027
- Sources: [CNBC Nov 26](https://www.cnbc.com/2026/11/26/china-ev-xpeng-humanoid-robots-household-chores.html) · [XPeng VLA 2.0 — Humanoid.guide](https://humanoid.guide/welcome-xpeng-vla-2-0/)

### AgiBot — 10,000th Robot Milestone
- AgiBot reports cumulative production of 10,000 general-purpose embodied robots
- Overtook Unitree as largest humanoid vendor by units in H1 2026 (per Omdia); ~80% of projected global humanoid shipments split between Unitree and AgiBot in 2026
- Source (date via search index): [ifactoryapp.com Chinese Humanoid Manufacturing](https://ifactoryapp.com/industries/manufacturing-plant/chinese-humanoid-manufacturing-agibot-xpeng-ubtech-byd)

### Unitree — Post-IPO Dynamics
- Listed on Shanghai STAR Market August 2026; stock slump post-IPO drawing CSRC scrutiny on sector financing
- Unitree G1 remains the reference platform for NVIDIA GR00T fine-tuning (Isaac ROS 5.1 GR00T reference architecture)

### Rare Earth Supply Chain — Nov 27 Deadline
- US-specific suspension of additional controls on gallium, germanium, antimony, and graphite expired Nov 27, 2026; status of renewal unconfirmed at time of writing
- Heavy rare-earth (dysprosium, terbium — critical for robot actuator magnets) export licensing from April 2025 regime: **permanently in force**, unaffected by any suspension
- Sources: [GlobalTradeAlert](https://globaltradealert.org/state-act/95168-china-temporary-suspension-of-additional-export-controls-for-rare-earth-related-technologies/) · [The National News Nov 9](https://www.thenationalnews.com/news/us/2026/11/09/china-extends-pause-on-rare-earth-export-curbs-for-two-months/) · [Carraglobe](https://carraglobe.com/china-rare-earth-export-controls-2026/)

---

## 7. Policy / Standards / Safety

### EU Industrial AI Blueprint — Nov 30
- EU Commission released new industrial AI plan specifically targeting robotics and manufacturing sectors; designed to simplify AI Act compliance for machinery OEMs
- Key timelines now in force for robot makers:
  - **Jan 20, 2027** — EU Machinery Regulation applies (nearest hard compliance date; conformity assessments required)
  - **Dec 2, 2026** — AI-generated content watermarking/labeling obligations (not robotics-specific, but applies to AI systems in products)
  - **Dec 2, 2027** — Stand-alone Annex III high-risk AI systems compliance
  - **Aug 2, 2028** — AI embedded in regulated products (machinery, medical devices) compliance
- Sources: [MLex Nov 30](https://www.mlex.com/mlex/artificial-intelligence/articles/2560597) · [Freshfields embodied AI analysis](https://www.freshfields.com/en/our-thinking/blogs/technology-quotient/embodied-ai-decoded-1-a-global-snapshot-of-the-rules-reshaping-robotics-and-emb-102n888) · [EU AI Act robotics compliance — RobotWale](https://robotwale.com/news/eu-ai-act-robotics-compliance)

### China Rare Earth Export Controls (see Section 6)

---

## 8. Conferences & Signals

### SPS 2026 — Nuremberg (Nov 24–26) ✅ *This week*
- Europe's leading industrial automation show; robotics highlights: Bosch Rexroth RoXi humanoid + iXi agentic AI
- Rockwell Automation's AGILOX acquisition announced the week prior (Nov 18) — strategic context for consolidation in European AMR market
- Source: [SPS 2026 Bosch Rexroth press release](https://www.pressebox.de/pressemitteilung/bosch-rexroth-ag/Bosch-Rexroth-zeigt-Agentic-AI-und-mobile-humanoide-Robotik-auf-der-SPS-2026/boxid/1319053)

### CoRL 2026 (Nov 9–12, Austin) — Key Takeaways *(just prior to window, signals carry)*
- NVIDIA keynote by Jim Fan (Project GR00T lead): "From Dreaming to Doing: World Action Models and Agentic Robotics"
- NVIDIA presented GR00T 2, Isaac Lab 3.0 (GA late Oct 2026) with modular physics-engine swap
- Source: [CoRL 2026 official](https://www.corl.org/) · [cryptobriefing.com CoRL keynote](https://cryptobriefing.com/nvidia-gr00t-2-isaac-lab-3-corl/)

### Looking Ahead: CES 2027 (Jan 6–9, Las Vegas)
- Samsung and LG both expected to unveil humanoid prototypes — first consumer-electronics-scale OEM entries
- Signal for silicon watch: what edge compute platforms Samsung and LG choose will reveal supply-chain preferences at consumer-price-point volumes

---

## So What — Strategic Implications

1. **Samsung entry resets the competitive landscape.** Consumer-electronics vertical integration (displays, Exynos/ISOCELL silicon, batteries, actuators at Samsung scale) could compress humanoid BOM below what pure-play startups can match. If Samsung's RX program reaches production in 2027–28, it changes the cost floor for the entire market — including for Intel's potential edge-silicon design wins in mass-market humanoids.

2. **China is executing the EV playbook for humanoids.** XPeng's automated production line (1 unit/2.5 min), AgiBot's 10,000th unit, and TrendForce's 94% output growth forecast for China in 2026 show Chinese OEMs applying EV mass-production infrastructure to humanoids at a pace Western players have not matched. Volume = data = model improvement = moat.

3. **Intel's edge-robotics position faces two-front squeeze.** NVIDIA is moving downstream into cost-sensitive mainstream robotics (Jetson T3000/T2000); Microchip-Hailo is integrating AI acceleration upward from the MCU layer. Intel's OpenVINO Physical AI GA and Core Ultra Series 3 design engagements are the near-term defense, but 130 engagements vs. NVIDIA's 2M-developer ecosystem is a significant scale gap.

4. **EU Machinery Regulation deadline (Jan 20, 2027) is 51 days away.** This is an immediate compliance action for any OEM shipping robots into the EU, not a future risk. Conformity assessments under the new Machinery Regulation must be complete at product launch. Robot OEMs without a compliance roadmap need one now.

5. **Watch next week:** CES 2027 pre-show announcements (Samsung/LG humanoid specs); confirmation of China Nov 27 gallium/germanium suspension renewal status; XPeng IRON first production unit confirmation; any US export control response to China rare earth deadline.

---

*Tags: products, humanoids, silicon, china, policy, conferences*
