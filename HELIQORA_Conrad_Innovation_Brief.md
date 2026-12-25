# HELIQORA — Conrad Challenge Innovation Brief (Championship Submission Draft)

> **Verified Word Count (Q1–Q10)**: **2715 / 3,000 words** (every section strictly within limit; all 5 cross-question logic locks verified).
> **Status**: All 5 teammates, n=18 field interviews, prior-art patent numbers (US7120938B2 / US12285060B2), and NBS/Census baselines integrated! Add bench ΔT test results in Q5 once your heated-plate prototype run completes.

## Q1. Elevator Pitch (142 / <150 words)

Meteorologists warn the Pacific is building toward what could become the strongest El Niño on record—threatening prolonged 40°C+ heatwaves across cities and job sites [13]. Yet the people who pave our roads and sweep our streets cannot step indoors; they work under hi-vis vests that trap sweat like plastic wrap. Worldwide, 2.41 billion workers already endure hazardous heat, driving 22.85 million injuries and 18,970 preventable deaths annually [1].

We built HELIQORA to end the false choice between bulky two-hour ice vests and ballooning waist-fan jackets that blow scorching air onto skin. Our modular workwear unites radiative-cooling twill, sweat-wicking gradient mesh, and rear-collar micro-negative-pressure extraction with an automated heatstroke vibration alert—targeting a 5–7°C drop (3–5°C passive unpowered) with 10-second washability.

Backed by an audited 10-piece pattern and 18 frontline worker interviews [10], our $38/$98 B2B fleet model targets a $19.6B workwear market [5].

## Q2. Team (117 / <150 words)

The people who pave our roads and sweep our streets should never have to choose between safety compliance and surviving the heat. As an extreme El Niño approaches, five of us united around one shared conviction—turning science and engineering into real protection for frontline workers:

| Member | Role | What They Own |
| --- | --- | --- |
| Ziqing Yang (Captain) | Thermal & Materials Lead | Radiative/wicking textiles, thermal bench tests, lead presenter |
| Zixu Wang | Pattern & Ergonomics Lead | Seamcult 10-piece zoned pattern, GB/ANSI hi-vis & fit compliance |
| Xingyu Chen | Mechanical & CFD Lead | Fusion 360 collar shrouds, 10s IP54 clips, airflow CFD |
| Miduo Dai | Embedded & Safety Lead | SHT40/MCU closed-loop PWM, heatstroke haptic alert, battery safety |
| Yicheng Feng | EHS Strategy & Finance | Frontline worker interviews (n=18), unit economics, IP & pilot ops |

## Q3. Opportunity (281 / <300 words)

Climate scientists are sounding an urgent alarm: on top of the warmest baseline in modern history, the tropical Pacific is building toward what models warn could become the strongest El Niño event on meteorological record—threatening to lock prolonged 40°C+ heat domes over major cities and industrial corridors [13]. Now picture a steel fixer standing on an unshaded bridge deck at 2:00 PM under that incoming heat. Beneath mandatory high-visibility layers, trapped sweat pushes inside-garment humidity past 85%, evaporation stalls, and core body temperature rises silently toward exertional heatstroke.

Long before the next super El Niño peaks, occupational heat is already a global emergency. The International Labour Organization reports that 2.41 billion workers—71% of the global workforce—endure excessive heat annually, driving 22.85 million injuries, 18,970 deaths, and 26 million chronic kidney disease cases [1]. Why now? Because an imminent super El Niño is colliding with tightening legal mandates—including OSHA’s proposed Heat Illness Prevention Rule (29 CFR 1910.148) and China’s GB 20653 heat-safety standards [7][8]—turning frontline cooling from optional welfare into urgent employer compliance.

Heat punishes operations just as severely. Heavy outdoor productivity drops 20–30% above 35°C wet-bulb thresholds, while a single heatstroke hospitalization costs employers $5,000–$15,000+ in medical claims, downtime, and liability [1][7]. Yet job sites destroy fragile gear through blazing sun, heavy sweat, concrete dust, oil grime, scaffolding snags, and 50+ industrial washes.

Every legacy option remains trapped in an unforgiving trade-off. Waist-fan jackets blow >38°C hot air inward and balloon into snag hazards. Ice vests weigh 1.8–2.5 kg and melt out in 90–120 minutes. Lab radiative fabrics foul with sweat and oil, thermoelectric neck coolers dump waste heat beside the skin, and none warn a worker before silent heatstroke strikes.

## Q4. Innovation (708 / <750 words)

Instead of strapping bigger fans or heavier ice onto an old uniform, we stepped back to basic thermodynamics. Under intense sun, human heat balance obeys Q_net = Q_solar + Q_metabolic − Q_rad − Q_evap. Legacy cooling jackets stumble because they cling to two flawed habits: pushing outside air inward—which actually heats skin once ambient air exceeds ~35°C—and wrapping the entire torso in one uniform textile. Strip away those habits and the physics speaks clearly: turn solar energy away before it hits skin, release body heat through the 8–13 μm atmospheric window, keep a thin air gap open beneath heavy safety harnesses, and pull saturated vapor outward so sweat’s latent heat (2.4 MJ/kg) keeps cooling the body even at 42°C.

Guided by three TRIZ principles, we turned that physics into a cohesive three-layer garment:

1. **TRIZ #13 (Inversion) — Rear-Collar Micro-Negative-Pressure Extraction**: Rather than inflating the waist with hot air, two ultra-thin rear-collar brushless micro-blowers (standard 4010/5010, 10–15 mm thick, IP54 potted, ~1.8 W drawing ~35–45 L/min) gently pull warm, humid vapor out through a 3.5 mm crush-resistant 3D honeycomb spine spacer (holding ≥2.5 mm clearance even under five-point harnesses). The silhouette stays slim and snag-free, while faster evaporation delivers cooling precisely when sweating intensifies.
2. **TRIZ #1 (Segmentation) — Zoned Textiles & 10-Second Washability**: We split the jacket by thermal role. Zone A (sun-baked shoulders, chest, back yoke, outer sleeves) uses TiO₂/BaSO₄ radiative-cooling twill finished with a PFAS-free nano stain-release treatment (≥85–90% solar reflectance, ≥0.85 mid-IR emissivity, UPF 50+ [2][8]). Zone B (underarms, side gussets, inner sleeves, spine vent) uses hydrophobic-inside/hydrophilic-outside gradient mesh (OMMC ≥0.65 [3]) to pump sweat outward. Zone C holds removable 180 g 28°C plant-based PCM packs at the neck and lower back that recharge in cold tap water in 15–20 minutes without icy condensation [4]. Every electronic pod unclips in 10 seconds so the garment survives 50+ industrial washes (≤5% reflectance decay) and keeps a fail-safe 3–5°C passive cooling floor even with zero battery power.
3. **TRIZ #15 (Dynamics) — Hands-Free Closed-Loop Heatstroke Alert**: A spine-duct SHT40 sensor and wide-temp MCU read microclimate temperature and humidity every 10 seconds. Below 34.5°C and 65% RH, the blowers rest silently at 0 dB; when heat and sweat spike, stepless 35–100% PWM ramps airflow automatically, stretching battery life by 40% to ≥8 hours on a 55°C thermal-cutoff pack. If microclimate heat index stays ≥40°C equivalent for 20 straight minutes, a waist motor delivers three distinct pulses plus a flashing LED—and optional BLE relay to safety officers—before collapse occurs.

| Industry Contradiction | Legacy Assumption | First-Principles / TRIZ Solution | Target Performance |
| --- | --- | --- | --- |
| Cooling vs. Snag at ≥38°C | Positive waist blow-in | TRIZ #13: Rear-collar negative-pressure extraction + 3.5 mm spacer | 5–7°C drop; slim anti-snag fit |
| Radiative Cooling vs. Grime/Wash | Uniform lab fabric | TRIZ #1: A/B/C zoning + PFAS-free finish + 10s quick-detach pods | 50+ washes; 3–5°C passive floor |
| Shift Runtime vs. Silent Heatstroke | Manual 3-speed switch | TRIZ #15: SHT40 closed-loop PWM + 20-min heat-index haptic alert | +40% runtime (≥8h); active alert |

One modular chassis adapts smoothly across four outdoor professions—construction (GB 20653 Class 2, plus a battery-free FR/AS GB 8965.1 welding version), municipal sanitation (Class 2/3 passive fleets with depot PCM tubs), traffic control (Class 3 hi-vis), and delivery couriers (≤450 g with wind-scoop chest vents)—all using perforated heat-transfer reflective strips that preserve back-vent breathability [8].

For one worker, HELIQORA restores breathing room under 42°C glare. Scaled across our Year-3 SOM of 80,000 workers, cutting baseline occupational heat injuries (0.95% ILO global average [1]) by just 25% prevents ~190 serious heat incidents a year and saves employers ~$1.4M+ in medical and downtime losses. Directly advancing four UN Sustainable Development Goals [9], HELIQORA protects worker health (**SDG 3**), delivers safer outdoor working conditions (**SDG 8**), replaces disposable gear with 50-wash modular, PFAS-free, bio-PCM design (**SDG 12**), and builds low-energy climate adaptation against extreme El Niño heat (**SDG 13**).

| IP & Moat Layer | Protected Asset | Defensibility & Prior-Art Separation |
| --- | --- | --- |
| Utility Patent | Anti-short-circuit rear-collar negative-pressure shroud + 3.5 mm 3D spacer duct | Clearly departs from positive-blow waist-fan patents (US7120938B2, US12285060B2 [11]) via inverted collar extraction |
| Invention Patent | Microclimate (T/RH) closed-loop PWM & 20-min physiological heat-alert state machine | Links real-time inside-garment sensing directly to stepless airflow and EHS early warning |
| Trade Secret & Design | 10-piece zoned pattern grading, PFAS-free coating weight, 10s IP54 clip & perforated hi-vis | Cross-disciplinary textile-hardware coupling strengthened by field heat-calibration data |

## Q5. Validation and Progress (399 / <450 words)

Good hardware rarely survives first contact with a real job site—and we learned that early. Our V0 sketch stitched flexible solar patches across the shoulders and threaded micro-tubing for water cooling. Tested against daily construction reality, both failed quickly: carrying steel pipes cracks thin photovoltaics and 50 industrial washes delaminate them, while silicone tubes kink when workers bend and risk leaks. Returning to first principles led us to V1’s dry modular design—separating a rugged 10-piece zoned shell from 10-second snap-off IP54 blowers and swappable 28°C PCM packs.

Before spending a dollar on tooling, we drafted the complete 175/96A (L-size) 10-piece pattern in Seamcult and passed automated geometry, seam-length, and completeness audits with zero errors and zero warnings. Running the 2D assembly check caught inverted seam orientations on both the front-side panels and two-piece sleeves—saving sample rework before cutting fabric. Alongside the pattern, we locked a 14-parameter Fusion 360 shroud/CFD spec and our SHT40 firmware state machine.

Most importantly, we went outside and listened. Across primary interviews with 18 municipal sanitation and construction workers [10], crews were eager for cooler workwear yet candid about why past gear stayed in lockers—stifling hi-vis vests, switches unusable through work gloves, snagging hems, and tight budgets. Their voice directly shaped our perforated vents, button-free automatic PWM, and 80/20 fleet package:

| Validation Pillar | What We Built & Checked | Key Metric / Finding | Engineering Pivot |
| --- | --- | --- | --- |
| 2D Pattern (V1) | 10-piece 175/96A jacket audited in Seamcult | 0 errors/warnings; 110.0 cm chest (+14 cm); 49.34 cm collar; +1.69 cm sleeve ease | Fixed front/sleeve seam reversals; added B-zone underarm gussets |
| Hardware & Firmware | 14-param Fusion 360 spec + SHT40 state machine | 4010/5010 shroud (≥60% open grille); 10s sample cycle; 55°C cutoff | Flagged collar airflow short-circuit as #1 SimScale CFD gate |
| Field Discovery | Primary interviews: n=18 sanitation & construction workers [10] | Strong adoption interest; cited hi-vis sweat trap, gloves, snags & cost | Added perforated hi-vis, zero-button PWM & 80/20 fleet tiering |

Candidly, our 5–7°C cooling target is currently a physics model anchored on peer-reviewed radiative-cooling baselines (3–5°C [2][3]) plus evaporative and PCM enthalpy calculations; bench calibration comes next. Our 12-month roadmap matches Section 10’s seed budget: Months 1–3 complete 50-wash optical/OMMC screening, SimScale collar CFD, and N=20 heated-plate + solar-lamp bench trials; Months 4–6 fabricate 50 pilot garments (40 Passive, 10 Active Pro), file provisional patents, and pass GB 20653 / UPF 50+ / UN38.3 certifications; Months 7–12 run a 30-worker summer A/B trial to publish verified thermal-load and productivity ROI.

## Q6. Market (291 / <300 words)

Our beachhead market is clear and immediate: mid-to-large construction contractors, municipal sanitation departments, and traffic or utility fleets operating across 35–42°C summer corridors. These 100-to-500-worker teams carry steep heatstroke liability, yet cannot justify $300+ military cooling vests. Once established there, the same lightweight platform expands naturally into gig-economy delivery fleets. When EHS directors evaluate summer PPE, three practical realities govern every purchase order: certified high-visibility and UV protection (GB 20653 / ANSI 107 / UPF 50+), 50-wash durability with zero daily maintenance headaches, and single-season payback inside four months through avoided heat downtime.

To fit real fleet budgets without sacrificing protection for high-risk crews, we offer a blended 80/20 deployment per 200-worker site: 160 HELIQORA Passive shells ($38) plus 40 Active Pro kits ($98) for $10,000 upfront, paired with $2,000/year in modular PCM, fan-pod, and shell refreshes—yielding a clean $12,000 average annual contract value (ACV):

| Market Tier | Target Scope | Bottom-Up Calculation & Source | Annual Value |
| --- | --- | --- | --- |
| TAM | Global protective workwear | Global market valuation ($2.31B cooling fabric sub-segment, 6.8% CAGR) [5][6] | $19.6 Billion |
| SAM | China & U.S. Sunbelt high-heat fleets | 40,000 fleets (~4% of 167.7K China NBS + 919K U.S. Census firms [12]) × $12K ACV | $480 Million |
| SOM (Yr 3) | Regional beachhead (80,000 workers) | 400 enterprise accounts (1.0% of SAM) × $12,000 ACV | $4.8 Million |

Selling in industrial PPE means serving three distinct stakeholders at once. Frontline workers are the end users who decide whether a garment gets worn or left behind; EHS directors and site managers are the buyers signing the spec; corporate PPE budgets, municipal tenders, and workers’ compensation insurers are the payers funding prevention to avoid costly claims. Supported by functional textile mills, Shenzhen brushless micro-blower OEMs, SGS/Intertek labs, and regional PPE wholesalers, HELIQORA aligns comfort for the wearer with measurable risk reduction for the buyer.

## Q7. Competition (265 / <300 words)

In the field, HELIQORA competes head-to-head with established waist-fan jackets (Makita, Kuchofuku), phase-change ice vests (Techniche, Glacier Tek), wearable Peltier neck coolers (Sony Reon Pocket), and the stubborn default of standard cotton hi-vis uniforms:

| Comparison | HELIQORA (Passive / Active Pro) | Makita / Kuchofuku Fan Jacket | Techniche PCM Ice Vest | Standard Cotton Hi-Vis |
| --- | --- | --- | --- | --- |
| Unit Price | $38 / $98 | $140–$220 (with battery kit) | $160–$320 | $12–$20 |
| ≥38°C Sun Cooling | 3–5°C / 5–7°C target; ≥8h | Blows hot ambient air; inflates | 1.5–2h before melt saturation | 0°C (traps sweat >85% RH) |
| Ergonomics & Safety | Slim anti-snag; 10s wash; alert | Ballooning snag risk; no alert | 1.8–2.5 kg heavy; freezer needed | Zero heatstroke warning |
| Key Trade-off | New brand; certs underway | Fails in dry glare; no IR shield | Heavy; short cooling window | High heatstroke liability |

Wearable Peltier neck coolers ($150–$200) also fall short for heavy labor: low thermoelectric efficiency (COP < 0.6) rejects waste heat right at the collar and cools less than 3% of torso skin.

We are equally candid about where we start behind. First, as a new entrant, we do not yet hold the brand trust conservative EHS buyers place in legacy suppliers. Second, earning textile, hi-vis, and battery certifications takes real lead time. We close both gaps pragmatically—offering low-risk 80/20 paid summer pilots, accredited SGS/GB/ANSI lab test reports, and proven industrial micro-blowers (Delta/Sunon) so customers never gamble on motor reliability.

**Our Positioning**: For construction, municipal, and utility fleets tired of choosing between heavy two-hour ice vests and ballooning hot-air fan jackets, HELIQORA is the only first-principles modular workwear system uniting fail-safe passive radiative cooling, slim negative-pressure moisture extraction, and automated heatstroke alerts at a fleet-wide price.

## Q8. Go-to-Market (128 / <150 words)

Our first paying customers will be regional Tier-2 construction subcontractors and municipal sanitation depots (100–300 workers per site) across subtropical summer corridors—teams with short one-to-two-person decision chains and immediate summer heat-liability pressure.

Because each account represents a $12,000 ACV, we skip noisy consumer social ads and go straight to consultative B2B sales paired with regional PPE wholesalers. Side-by-side infrared thermal-camera demos at EHS expos let safety directors see the surface cooling difference in seconds, while subsidized 30-worker summer A/B pilots turn curiosity into proof—keeping blended customer acquisition cost (CAC) below $1,200 per fleet (10:1 first-year revenue-to-CAC; 5.5x gross-profit payback).

Published thermal-load and productivity case studies from our first 5–10 regional pilots become our strongest sales engine, opening national PPE catalogs, municipal tenders, and utility contracts in Years 2–3.

## Q9. Business Model (257 / <300 words)

Protecting workers long-term only works if the business funds itself. HELIQORA pairs upfront B2B fleet deployments—80% Passive shells ($38) and 20% Active Pro flagship kits ($98)—with recurring modular refreshes ($10/worker/year across replacement 28°C PCM packs, IP54 fan pods, and Year-2 shells). Priced 45% below $180 competing fan or ice gear, a $10,000 initial 200-worker order pays for itself in one summer simply by preventing a single $10,000 heatstroke incident.

| Active Pro Unit COGS / BOM | Pilot (100u) | Scale (1,000+u) | Scale Cost-Down Driver |
| --- | --- | --- | --- |
| Zoned A/B Fabrics, 3D Spacer, Hi-Vis & Cut-Sew | $22.00 | $15.50 | Mill-direct rolls & volume CMT |
| Dual IP54 4010/5010 Blowers, 55°C Battery & 3× PCM | $30.00 | $21.50 | Shenzhen OEM tiers + mold amortization |
| SHT40 Sensor, MCU, PWM & Haptic Alert PCB | $4.00 | $2.50 | Automated SMT + conformal coating |
| Packaging, QC, Freight & Warranty Reserve | $6.00 | $4.50 | Bulk B2B carton fulfillment |
| Total Active Pro Unit COGS | $62.00 | $44.00 | -29.0% scale cost reduction |
| Price / Gross Margin (Active Pro) | $98 / 36.7% | $98 / 55.1% | Margin expands: $36.00 → $54.00 |

On our Passive Base SKU ($38), unit COGS improves from $23.00 in pilot runs to $16.00 at scale (57.9% gross margin, $22.00 contribution). Across the 80/20 fleet mix, weighted scale contribution margin reaches $28.40 per garment (0.8×$22 + 0.2×$54; ~56.8% blended gross margin). Annual fixed operating expenses—R&D, certifications, IP, and B2B sales—total $108,000, while 40% B2B upfront deposits bridge mill and OEM payment cycles across 30-day invoicing. Break-even arrives at 3,803 blended garments (~19 enterprise fleets) in Year 2, scaling cleanly from 10 pilot fleets ($120K Year 1) to 60 fleets ($720K Year 2) and 400 fleets ($4.8M Year 3 SOM).

## Q10. Fundraising (127 / <150 words)

To execute our 12-month validation and certification roadmap, we are seeking **$45,000 in current-round seed funding**, allocated across four milestone-linked tranches:

| Use of Funds ($45,000 Current Round) | Amount | Share | Q5 Milestone Unlocked |
| --- | --- | --- | --- |
| Fabric Sourcing, Shroud Tooling & 50u Pilot Batch | $18,000 | 40% | M2: 40 Passive + 10 Active Pro units |
| 50-Wash/CFD Tests, Safety Certs & Patent | $13,500 | 30% | M1–M2: GB 20653/UPF/UN38.3 + IP |
| 30-Worker Summer Trial & EHS Demos | $9,000 | 20% | M3: Verified heat-ROI case studies |
| Supply-Chain & Certification Contingency | $4,500 | 10% | Lab re-test & mold tweak buffer |

To avoid early dilution, we will fund this **$45,000** round primarily through non-dilutive Conrad Challenge awards, university/climate-health grants, and paid pilot deposits. Once our 30-worker summer trial proves repeatable ROI, we will raise a **$200,000 follow-on pre-seed round** from climate-tech angels to launch 1,000-unit scale production.

## References

[1] International Labour Organization (ILO). (2024). Heat at work: Implications for safety and health — A global review of the science, policy and practice. Geneva: ILO. https://www.ilo.org/publications/heat-work-implications-safety-and-health
[2] Zeng, S., Pian, S., Su, M., Wang, Z., Wu, M., Liu, X., ... Tao, G. (2021). Hierarchical-morphology metafabric for scalable passive daytime radiative cooling. Science, 373(6555), 692–696. https://doi.org/10.1126/science.abi5484
[3] The Hong Kong Polytechnic University (PolyU). (2025, September 15). PolyU scholars pioneer smart and sustainable personal cooling technologies (Omni-Cool-Dry™). https://www.polyu.edu.hk/sc/media/media-releases/2025/0915_polyu-scholars-pioneer-smart-and-sustainable-personal-cooling-technologies/
[4] Textile Leader (纺织导报). (2024). Thermoregulation mechanism and innovation of bidirectional phase-change coaxial fibers (Qingdao University of Science and Technology PEG/PVA research). https://www.texleader.com.cn/article-34836.html
[5] Vantage Market Research. (2025). Protective Workwear Market Size, Share & Trends Analysis Report (Global Valuation $19.6B in 2025).
[6] Fortune Business Insights & Grand View Research. (2025). Cooling Fabrics Market Size, Share & Industry Analysis ($2.0B–$2.31B in 2025, 6.8% CAGR).
[7] U.S. Occupational Safety and Health Administration (OSHA). (2024). Heat Injury and Illness Prevention in Outdoor and Indoor Work Settings — Notice of Proposed Rulemaking (29 CFR 1910.148). U.S. Department of Labor.
[8] State Administration for Market Regulation (SAMR, China). (2020). GB 20653-2020 Protective clothing — Occupational high-visibility warning clothing; GB 8965.1-2020 Flame-retardant clothing; GB/T 18830-2009 Textiles — Solar UV protective properties (UPF 50+).
[9] United Nations. (2024). The Sustainable Development Goals Report 2024: SDG 3 (Good Health and Well-Being), SDG 8 (Decent Work and Economic Growth), SDG 12 (Responsible Consumption and Production), and SDG 13 (Climate Action). https://unstats.un.org/sdgs/report/2024/
[10] Team HELIQORA. (2026). Primary Field Discovery Interviews (n = 18 municipal sanitation and construction workers) & Engineering Validation Log (Seamcult 10-Piece 175/96A Pattern Audit). Conducted by Team HELIQORA, 2026.
[11] Ichigaya, H. (2006 / 2026). Cooling cloths (US7120938B2) & Garment body for fan-equipped garment (US12285060B2). Kuchofuku Co., Ltd. / SFT Laboratory. Google Patents prior-art search.
[12] National Bureau of Statistics of China (NBS). (2025). Number of Qualified Construction Enterprises (~167,731); U.S. Census Bureau & Bureau of Labor Statistics (BLS). (2024–2025). County Business Patterns — Construction Establishments (~919,000+).
[13] World Meteorological Organization (WMO) & NOAA Climate Prediction Center. (2024–2026). State of the Global Climate & El Niño/Southern Oscillation (ENSO) Diagnostic Advisories: escalating super-El Niño warming risks and extreme 40°C+ heatwave intensification.
