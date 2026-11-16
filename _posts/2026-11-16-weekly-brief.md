---
layout: post
title: "Weekly Robotics Brief — 2026-11-16"
date: 2026-11-16
tags: [funding, humanoids, silicon, china, foundation-models, products, policy]
---

# Weekly Robotics Brief — Week of 2026-11-16

## TL;DR
- **NVIDIA leadership crisis**: Jensen Huang resigned (Nov 11–13) amid a China chip-smuggling scandal; Collette Kress named interim CEO — biggest ecosystem shock of the year for robotics AI.
- **ASUS enters humanoids**: Gallop robot demonstrated working its own factory assembly line (Nov 15), running on Jetson AGX Thor.
- **Boston Dynamics Atlas goes wheels**: Experimental wheeled Atlas shows whole-body control capabilities (Nov 9).
- **Runway Praxis-1 open weights**: 27B world-action model released Apache 2.0, benchmarks edge out π0.5 and Cosmos3.
- **China blocks SoftBank–ABB deal**: China's foreign investment review blocked SoftBank's $5.4B ABB Robotics acquisition — data-sovereignty move with broad industry implications.

---

## 1. Funding & M&A

| Company | Stage | Amount | Lead | What they build | Compute | Source |
|---|---|---|---|---|---|---|
| Agility Robotics (AGLT) | SPAC IPO | ~$465M gross | Churchill Capital XI + Foxconn PIPE | Digit humanoid, warehouses | Jetson AGX Thor | [The Robot Report](https://www.therobotreport.com/agility-robotics-begins-trading-on-nasdaq/) |
| SoftBank ↔ ABB Robotics | M&A (blocked) | $5.4B | SoftBank | ABB's industrial robotics business | ARM/multi | [Automate.org](https://www.automate.org/robotics/industry-insights/china-blocks-softbanks-planned-abb-robotics-acquisition/anc) |

**Agility Robotics (AGLT)** completed its SPAC merger with Churchill Capital Corp XI on Nov 4 and began trading on Nasdaq Nov 5 at ~$2.5B valuation. Gross proceeds ~$465M (SPAC trust ~$164M + Foxconn-led PIPE ~$201M + $100M side round). Stock closed the first week near $9.90, below the $10 deal price. First US pure-play humanoid company listed publicly. [(GeekWire)](https://www.geekwire.com/2026/agility-robotics-co-founder-on-its-nasdaq-debut-lessons-from-amazon-and-the-future-of-work/) [(SEC S-1)](https://www.sec.gov/Archives/edgar/data/0002074973/000121390026118037/ea0311221-s1_agility.htm)

**SoftBank–ABB blocked** (Nov 5): China's foreign investment security review body prohibited SoftBank's $5.4B acquisition of ABB's robotics China operations, citing concerns about transfer of manufacturing capability and robotics data to Japan. ABB and SoftBank are in "close dialogue." ABB's China robotics unit employs 12,700+; >90% of ABB robots for Chinese customers are made locally. [(Evertiq)](https://evertiq.com/news/2026-11-05-china-blocks-softbanks-purchase-of-abbs-robotics-business-in-china) [(Telecoms.com)](https://www.telecoms.com/ai/softbank-s-robot-strategy-gets-a-china-shaped-spanner-in-the-works)

---

## 2. Product launches & demos

**ASUS Gallop** (Nov 15): ASUS unveiled its first humanoid, now deployed at an ASUS group EMS factory learning to pack 15 types of motherboard accessories. Fixed-base dual-arm form factor. Runs on **NVIDIA Jetson AGX Thor**. Learns from head-cam recordings of skilled workers. Targets 99.5% success / 20s cycle (development target, not yet published result). Wheeled variant + proprietary dexterous hand planned for 2027; customer demos at Computex 2027; market availability H2 2028. [(The Gadgeteer, Nov 15)](https://the-gadgeteer.com/2026/11/15/asus-is-teaching-its-first-humanoid-the-way-factories-teach-people/) [(ASUS Press)](https://press.asus.com/blog/factory-proven-physical-ai-asus-gallop-humanoid-robot)

**Boston Dynamics Atlas – Wheeled research variant** (Nov 9): BD released video of Atlas with scooter wheels replacing feet, testing actuator limits and AI whole-body control. 360° spinning jumps demonstrated. Research-only testbed — BD explicitly stated this is not a commercial pivot. Findings to influence standard Atlas development. [(Interesting Engineering)](https://interestingengineering.com/ai-robotics/boston-dynamics-atlas-wheeled-robot) [(Korea JoongAng Daily)](https://www.koreajoongangdaily.com/business/atlas-is-on-a-roll-hyundais-humanoid-robot-trades-feet-for-wheels/12965255)

**Konka 5th-gen humanoid** (Nov 11, China): Chengdu Humanoid Robot Innovation Center officially released its Gen 5 Konka robot built on a proprietary integrated embodied intelligence system. Limited technical specs available publicly. [(Gasgoo/Autonews)](https://autonews.gasgoo.com/articles/news/fifth-generation-konka-humanoid-robot-officially-released-2120489069259431937)

**Figure AI production scale**: CEO Brett Adcock shared Nov 2 video of rows of F.03 humanoids at headquarters. Figure has reportedly tripled production in 90 days. *(date via search index)* [(RuntimeWire)](https://runtimewire.com/article/brett-adcock-figure-f03-humanoids-hq-video)

---

## 3. Foundation models & software

**Runway Praxis-1 — Open weights released** (November 2026): Runway's world-action model (WAM) is now publicly available under **Apache 2.0** with open weights on Hugging Face. 27B-parameter mixture-of-experts diffusion transformer predicting video and actions jointly; a small action expert reads the video model's internal state as it imagines future frames. Company-reported benchmark: 46.2% success on NVIDIA RoboLab-120 (1,200 episodes) vs. 42.9% (FLUX 3 Action), 36.8% (Cosmos3 Nano), 28.0% (π0.5). LoRA adaptation for custom embodiments supported. [(Runway blog)](https://runway.com/news/praxis-1-is-now-available) [(The Robot Report)](https://www.therobotreport.com/runway-introduces-praxis-1-world-action-model-robotics/) [(Robotics & Automation News)](https://roboticsandautomationnews.com/2026/10/01/runway-moves-into-robotics-with-open-weight-praxis-1-ai-model/105402/)

**Physical Intelligence π API beta** (ongoing): PI's models available via Pi API beta for data upload, fine-tuning, and cloud-hosted inference. Newest model π₀.₇ described as a "steerable generalist robotic foundation model." No November-specific release; GA pace to watch. [(pi.website)](https://www.pi.website/blog)

---

## 4. Customer deployments

**Serve Robotics** opened its outdoor delivery robot network to third-party operators this week. Network now includes 2,000+ robots. Developers can build services on top of the fleet directly. *(date via search index — The Robot Report Nov headline)*

Nothing new on Amazon, BMW, GXO, or Foxconn production deployments this specific week.

---

## 5. Competitive silicon watch ⚠️

**⚠️ NVIDIA CEO crisis (Nov 11–13) — HIGHEST-SIGNAL ITEM**: Jensen Huang resigned following a scandal in which his partner Alice Huang (executive at Megaspeed) is alleged to be a Chinese Ministry of State Security asset involved in smuggling NVIDIA chips into China. Collette Kress named interim CEO; Harvey C. Jones named board chair. NVIDIA stock fell ~18.5%. Bipartisan Congressional calls to tighten China export rules on NVIDIA chips. This creates near-term strategic uncertainty across every robotics OEM that depends on NVIDIA silicon. [(CNBC, Nov 11)](https://www.cnbc.com/2026/11/11/nvidia-jensen-huang-congress-resign-ai-chips.html) [(TechCrunch, Nov 13)](https://techcrunch.com/2026/11/13/export-banned-nvidia-chips-are-behind-chinas-most-powerful-ai-models-uh-oh-jensen) [(The Robot Report)](https://www.therobotreport.com/nvidia-replaces-ceo-amid-china-ai-and-robotics-concerns/)

**⚠️ Rockchip RK3588 displacing NVIDIA in Chinese humanoids (Nov 13)**: Fierce Sensors reports AgiBot/Zhiyuan, LimX Dynamics, and Galbot deploying Rockchip RK3588-based platforms — avoiding CUDA dependency by design. Direct Intel-pressure implication: Chinese players building non-CUDA stacks may also bypass Intel; Rockchip, MediaTek, and Horizon Robotics are the primary beneficiaries. [(Fierce Sensors)](https://www.fiercesensors.com/sensors-fusion/huangs-exit-gives-physical-ai-firms-reason-break-nvidia-habit)

**Microchip-Hailo acquisition closed** (Sept 21, 2026, context): Microchip Technology completed acquisition of Hailo, adding edge AI accelerators, vision processors, and robotics chips. New combined offering could compete at the cobot/AMR tier where cost sensitivity is high. [(Microchip IR)](https://ir.microchip.com/news-events/press-releases/detail/1415/microchip-technology-completes-acquisition-of-hailo)

**Qualcomm Arduino VENTUNO Q**: Dragonwing IQ-8275-based dev platform, priced under $300. No new announcement this week but positioned as the sub-$300 alternative to Jetson. [(Futurum)](https://futurumgroup.com/insights/can-qualcomms-arduino-ventuno-q-break-nvidias-grip-on-edge-ai-for-robotics/)

**Intel**: OpenVINO Physical AI GA targeted for H2 2026; 130+ customers on Core Ultra Series 3 for edge AI robotics as of Computex 2026. No new November announcement confirmed. [(Intel Newsroom)](https://newsroom.intel.com/?p=8542)

---

## 6. China robotics ecosystem

**SoftBank–ABB blocked** (Nov 5): China's SAMR security review body blocked the $5.4B deal — first high-profile use of this mechanism specifically against a robotics acquisition. Beijing signaling it will protect robotics data, manufacturing capability, and local employment. Sets precedent. [(Evertiq)](https://evertiq.com/news/2026-11-05-china-blocks-softbanks-purchase-of-abbs-robotics-business-in-china) [(Automate.org)](https://www.automate.org/robotics/industry-insights/china-blocks-softbanks-planned-abb-robotics-acquisition/anc)

**Chinese humanoids expanding overseas** (Nov 6): Unitree and AgiBot robots demonstrated before South Korean lawmakers at October parliamentary audit, pressing Seoul on competitiveness. Korean manufacturers now evaluating Chinese humanoids at sub-$50K price points. *(date via search index)* [(The Gadgeteer)](https://the-gadgeteer.com/2026/11/06/chinese-humanoid-robots-south-korea/)

**Rockchip RK3588 stack** (Nov 13): AgiBot/Zhiyuan, LimX Dynamics, Galbot using RK3588-based robots — avoids CUDA and Western silicon dependencies. Direct implication for Western silicon market share. [(Fierce Sensors)](https://www.fiercesensors.com/sensors-fusion/huangs-exit-gives-physical-ai-firms-reason-break-nvidia-habit)

**Konka Gen 5** (Nov 11): Released from Chengdu innovation center. Limited spec disclosure. [(Gasgoo)](https://autonews.gasgoo.com/articles/news/fifth-generation-konka-humanoid-robot-officially-released-2120489069259431937)

**Scale context**: MIIT goal = 10,000 commercial humanoid units deployed by end-2026. Industry estimates of 22,000–40,000 units shipped globally in H1 2026, majority Chinese-made. Unitree ~5,900 units (2025), AgiBot ~5,168 units (2025). [(humanoidintel.ai)](https://humanoidintel.ai/news/china-humanoid-robots-factory-deployment-2026/) [(Rest of World)](https://restofworld.org/2026/china-humanoid-robots-unitree-agibot-tesla-optimus/)

---

## 7. Policy / standards / safety

**China foreign investment security blocks SoftBank–ABB** (Nov 5): First use of China's foreign investment security review to block a pure robotics acquisition. Data and manufacturing sovereignty rationale. Potential precedent for further blocking of foreign M&A in robotics and AI. [(Evertiq)](https://evertiq.com/news/2026-11-05-china-blocks-softbanks-purchase-of-abbs-robotics-business-in-china)

**US Congressional action on NVIDIA exports** (Nov 11–13): Following chip-smuggling scandal, bipartisan calls to tighten NVIDIA's China export controls. No legislation passed yet; watch for executive action. [(CNBC)](https://www.cnbc.com/2026/11/11/nvidia-jensen-huang-congress-resign-ai-chips.html)

**EU Machinery Regulation**: Machinery Directive 2006/42/EC superseded by EU Regulation 2023/1230 on **January 20, 2027** — 65 days away. ISO 10218:2025 not yet a harmonized standard in EU Official Journal, complicating CE compliance pathways. [(ASTOR)](https://www.astor.com.pl/en/articles/safety-standards-in-robotics-new-legal-regulations-coming-into-force-in-2027/)

---

## 8. Conferences & signals

**GITEX World RobotiX 2026 (Dec 8–11, Dubai Exhibition Centre)**: New robotics showcase within GITEX GLOBAL. Exhibitors include Unitree, UBTECH, AiMOGA, DEEP Robotics, UAE's Micropolis Robotics. Organizers cite 300% YoY growth in global humanoid shipments H1 2026 (Counterpoint Research — treat as industry estimate). Announced in early November. [(WAM)](https://www.wam.ae/en/article/17iq7yg-gitex-world-robotix-2026-brings-humanoid-debuts) [(Robotics Tomorrow, Nov 10)](https://www.roboticstomorrow.com/news/2026/11/10/gitex-world-robotix-2026-brings-humanoid-debuts-and-next-gen-embodied-artificial-intelligence-ai-to-dubai/27358/) [(IntelligentCIO)](https://www.intelligentcio.com/me/?p=139866)

**Sanctuary AI RFM-004 commercial launch** (rumored Nov 18, Vancouver): Listed on humanoid calendar as commercial launch; source metadata inconsistent. Confirm directly with Sanctuary before acting on this. *(rumored)*

---

## So what — strategic implications

1. **NVIDIA in chaos = rare window for alternatives.** Huang's departure plus Congressional pressure on China exports creates genuine near-term uncertainty in NVIDIA's robotics roadmap. Intel (OpenVINO Physical AI + Core Ultra Series 3), Qualcomm (VENTUNO Q), and Microchip/Hailo have a rare moment to advance OEM conversations. Watch for design hedging in next-gen robot platforms.

2. **China is building a sovereign silicon stack.** Rockchip RK3588 in AgiBot, LimX, and Galbot isn't incidental — it mirrors the SAMR logic that blocked ABB–SoftBank: Beijing does not want foreign silicon at scale in Chinese humanoids. This compresses Intel's addressable market in the highest-volume humanoid region.

3. **Humanoid unit-economics floor is falling fast.** ASUS — an electronics OEM with zero prior robotics pedigree — debuted a humanoid in its own factory in under 18 months of development, running off-the-shelf Jetson AGX Thor. The integration barrier is now a software and application problem, not a hardware one. BOM commoditization accelerates.

4. **Runway Praxis-1 (Apache 2.0) pressures the foundation-model layer.** A LoRA-adaptable world-action model at no licensing cost benchmarks above π0.5 and Cosmos3 on published metrics. Watch Physical Intelligence's API beta pricing and NVIDIA GR00T's enterprise response.

5. **Watch next week**: NVIDIA board investigation resolution and new CEO clarity; whether ABB announces an alternative buyer or carve-out structure; OpenVINO Physical AI H2 GA confirmation; Sanctuary AI RFM-004 launch verification.
