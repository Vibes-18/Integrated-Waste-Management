# Plastic Recycling & Reprocessing Plant — Kushalnagar
## Technical & Commercial Feasibility Study

*Kodagu District, Karnataka · July 2026 · Companion to `Kushalnagar_Plastic_Recycling_Model.xlsx`*

---

## Executive Summary — read this first

**The finding that determines everything else: Kushalnagar town generates only ~0.63 TPD of recoverable plastic.** That is not enough to feed even a 1 TPD plant. The plant is viable only as a *district-and-regional aggregator*, not as a municipal facility processing its own town's waste.

With district aggregation (Madikeri, Virajpet, Somwarpet, plus Kodagu's 2,300 registered homestays and 150 hotels), total realistic feedstock is **~3.1 TPD**.

| Capacity | Feedstock | Net CAPEX | EBITDA | IRR | Payback | Verdict |
|---|---|---|---|---|---|---|
| 1 TPD | OK | ₹74 L | ₹10 L/yr | 7.8% | 8 yr | **Too small — sub-scale** |
| **3 TPD** | **OK** | **₹163 L** | **₹54 L/yr** | **29.1%** | **4 yr** | **Recommended** |
| 5 TPD | Short 1.9 TPD | ₹244 L | ₹98 L/yr | 35.3% | 4 yr | Only with wider catchment |
| 10 TPD | Short 6.9 TPD | ₹406 L | ₹222 L/yr | 46.8% | 3 yr | Competes with Mysuru — unrealistic |

**Recommendation: build 3 TPD, on a site laid out for 5 TPD.** The larger capacities show better returns only because the model assumes they find feedstock — which the feedstock check flags they cannot.

**The two variables that decide profitability** are pellet selling price and scrap procurement cost. Electricity tariff — the thing most people worry about — is a second-order concern.

---

# PART 1 — THE MECHANICAL RECYCLING PROCESS

## 1.1 Process overview

```
PROCUREMENT → SORTING → SIZE REDUCTION → WASHING → DRYING
   → [AGGLOMERATION] → EXTRUSION → PELLETISING → QC → BAGGING
```

Two possible exit points, and choosing between them is a core commercial decision:

- **Exit at washed flake** — lower capex, lower opex, lower price (~₹32/kg)
- **Exit at pellet** — adds extrusion, higher price (~₹45/kg)

At 3 TPD the pelletising step is worth **~₹26 lakh/year** in extra EBITDA. It pays.

---

## 1.2 Stage-by-stage detail

### Stage 1 · Collection & Procurement

**Purpose:** secure consistent, correctly-graded feedstock. This is the commercial heart of the business, not a logistics afterthought.

**Sources, in order of value:**

| Source | Quality | Typical cost (₹/kg) | Notes |
|---|---|---|---|
| Post-industrial scrap | Excellent — clean, single-polymer | 30–45 | Best margin, hardest to secure |
| MRF-sorted municipal | Moderate | 12–18 | Your own MRF output |
| Kabadiwala / aggregator | Variable | 10–20 | Existing informal network |
| Hotel / homestay | Good — mostly PET, HDPE | 12–16 | Kodagu tourism advantage |
| Agricultural film | Poor — heavily soiled | 6–12 | High wash losses |

**Best practice:** contract 60%+ of feedstock on standing agreements before commissioning. Spot-market dependence is the most common cause of Indian recycling plants running at 40% utilisation.

**Challenge:** informal aggregators already capture high-value plastic efficiently. You compete on price and reliability of payment, not on access.

---

### Stage 2 · Sorting & Segregation

**Purpose:** achieve single-polymer streams. Mixed polymers produce brittle, unsellable pellets.

| Method | Capex | Throughput | Accuracy | Fit for Kushalnagar |
|---|---|---|---|---|
| **Manual picking belt** | ₹2–4 L | 300–800 kg/hr | 85–92% | **Yes — start here** |
| Density / sink-float | ₹6–12 L | 500–1500 kg/hr | 95%+ for PE/PP vs PET/PVC | **Yes — essential** |
| Air classifier | ₹4–8 L | 500–1000 kg/hr | Good for film vs rigid | Optional |
| NIR optical sorter | ₹60–150 L | 1–3 TPH | 95–98% | **No — not at 3 TPD** |
| Electrostatic | ₹40–80 L | 500 kg/hr | High | No |

**Sink-float physics** — the cheapest polymer separation available:

| Polymer | Density (g/cm³) | Behaviour in water |
|---|---|---|
| PP | 0.90–0.91 | Floats |
| LDPE | 0.91–0.93 | Floats |
| HDPE | 0.94–0.96 | Floats |
| PS | 1.04–1.07 | Sinks |
| PET | 1.34–1.39 | Sinks |
| PVC | 1.30–1.45 | Sinks |

Water alone separates polyolefins (PP/PE) from PET/PVC/PS. Salt or alcohol solutions give finer cuts.

**Critical:** **PVC must be removed before extrusion.** It decomposes above ~200 °C releasing HCl, which corrodes the barrel and screw and degrades the whole batch. A single PVC bottle in a PET run can ruin the output.

**Power:** manual line ~5–10 kW; sink-float with pumps ~15–25 kW.

---

### Stage 3 · Size Reduction

Three distinct operations, often confused:

| Operation | Input | Output size | Machine | Power |
|---|---|---|---|---|
| **Shredding** | Bulky, mixed | 30–80 mm | Single/twin-shaft shredder | 15–45 kW |
| **Granulation** | Pre-shredded | 8–15 mm | Granulator, screen-controlled | 20–60 kW |
| **Crushing/pulverising** | Granulate | Powder (<1 mm) | Pulveriser | 30–75 kW |
| **Flaking** | Film/sheet | 10–20 mm | Flaker | 15–40 kW |

**Target for pelletising: 8–12 mm granulate.**

**Operating notes:**
- Screen size sets output; smaller screens mean lower throughput and higher power draw
- Blade clearance 0.2–0.5 mm; wider clearance produces fines and dust
- **Rotor blades are your main consumable** — resharpen every 200–400 operating hours, replace every 3–5 resharpenings
- Film requires knife-type cutting, not impact crushing

**Common challenge:** heat build-up softens PE/PP and clogs screens. Solution — feed intermittently, use water-cooled rotors for film.

**Power consumption:** 60–120 kWh/tonne across the size-reduction stage.

---

### Stage 4 · Washing & Contamination Removal

**Purpose:** remove dirt, labels, adhesives, food residue, oils.

**Typical sequence:**
1. **Pre-wash soak tank** — loosens gross soil
2. **Friction washer** — high-speed paddles, mechanical scrubbing
3. **Hot wash** (PET, oily feedstock) — 70–85 °C with 1–2% caustic (NaOH)
4. **Sink-float tank** — polymer separation plus grit removal
5. **Rinse** — removes caustic and fines
6. **Dewatering** — centrifugal spin dryer

| Parameter | Cold wash | Hot wash |
|---|---|---|
| Temperature | Ambient | 70–85 °C |
| Chemical | Detergent | NaOH 1–2% |
| Water use | 2–4 m³/t | 4–8 m³/t |
| Energy | 30–50 kWh/t | 120–200 kWh/t |
| Needed for | PE/PP rigid | PET, oily, labelled |

**Water recirculation is not optional in Kodagu.** With a settling tank plus filtration, 70–80% recycling is achievable, cutting consumption to ~3 m³/tonne. **An ETP is mandatory under KSPCB consent** — wash effluent carries suspended solids, oils and caustic, and Kushalnagar sits on the Cauvery. Given the documented KSPCB action against Kushalnagar establishments discharging to the river, effluent compliance here will be scrutinised more than elsewhere.

**Loss at this stage: 8–15%** of input mass.

---

### Stage 5 · Drying & Moisture Control

**Purpose:** get moisture below the extrusion threshold. This single parameter determines pellet quality more than any other.

| Polymer | Max moisture before extrusion | Drying temp | Time |
|---|---|---|---|
| PE, PP | 0.05–0.1% | 80–90 °C | 1–2 hr |
| PS | 0.05% | 70–80 °C | 2 hr |
| **PET** | **0.005%** | **160–170 °C** | **4–6 hr, desiccant** |
| PA (Nylon) | 0.05–0.1% | 80–100 °C | 4–8 hr, desiccant |
| PC | 0.02% | 120 °C | 4 hr, desiccant |
| ABS | 0.1% | 80 °C | 2–3 hr |

**Why it matters:** water at extrusion temperature flashes to steam, creating voids, silver streaking and surface defects. Worse, for **condensation polymers — PET, PA, PC — moisture causes hydrolytic chain scission**, permanently destroying molecular weight. A wet PET run produces low-viscosity pellets that no buyer will accept.

**Equipment:**
- Centrifugal spin dryer (mechanical dewatering) — first stage
- Hot air dryer — adequate for PE/PP
- Desiccant dryer — mandatory for PET/PA/PC, dew point −40 °C

**Power:** 40–80 kWh/t (PE/PP); 150–250 kWh/t (PET desiccant).

---

### Stage 6 · Agglomeration / Densification

**Only for film and low-bulk-density material.**

Film has bulk density 20–50 kg/m³ — far too low to feed an extruder screw. Agglomeration uses frictional heat plus a water quench to sinter film into irregular crumb at 300–400 kg/m³.

**Operating parameters:** friction chamber, no external heating; water quench triggers densification; 150–500 kg/hr typical; power 45–90 kW.

**Skip this stage entirely if processing only rigid plastics.**

---

### Stage 7 · Extrusion

**Purpose:** melt, homogenise, filter and de-gas the polymer.

**Machine configuration for recycling:**
- **Single-screw, L/D 28:1–33:1** — standard, robust, adequate for most repro work
- **Twin-screw co-rotating** — better mixing and devolatilisation; needed for compounding or heavily contaminated feed; costs 2–3×
- **Vented (two-stage) screw** — vacuum port removes residual moisture and volatiles. **Strongly recommended for recycled feedstock**
- Compression ratio 3:1–4:1

**Melt filtration** — the quality gate:

| Screen mesh | Removes | Application |
|---|---|---|
| 40–60 | Coarse contaminants | First pass, dirty feed |
| 80–100 | Standard | General repro |
| 120–150 | Fine particulate | Premium pellets |

Continuous screen-changers (hydraulic or laser-filter) avoid line stoppage. Manual changers are cheaper but cost you 5–15 minutes per change.

**Typical extrusion temperature profiles (°C, feed → die):**

| Polymer | Zone 1 | Zone 2 | Zone 3 | Die |
|---|---|---|---|---|
| LDPE | 140 | 160 | 175 | 180 |
| LLDPE | 160 | 180 | 195 | 200 |
| HDPE | 170 | 190 | 205 | 210 |
| PP | 180 | 200 | 220 | 225 |
| PS | 170 | 190 | 205 | 210 |
| ABS | 190 | 210 | 225 | 230 |
| PET | 250 | 270 | 280 | 285 |
| PA6 | 230 | 245 | 255 | 260 |
| PC | 260 | 280 | 290 | 295 |
| **PVC** | **150** | **165** | **175** | **180** | 

*PVC requires dedicated equipment and stabiliser packages — do not run it on a shared line.*

**Screw speed:** 60–120 rpm typical. **Residence time:** 30–90 seconds — longer means more thermal degradation.

**Power:** 250–400 kWh/tonne — this is the largest single energy consumer in the plant.

---

### Stage 8 · Pelletising

| Method | Description | Suits | Pellet form |
|---|---|---|---|
| **Strand + water bath + cutter** | Strands drawn through water, air-dried, chopped | PE, PP, PS, ABS | Cylindrical 3×3 mm |
| **Die-face / hot cut** | Blades cut at die face, air-cooled | PE, PP, film repro | Irregular/lens |
| **Underwater** | Cutting in water chamber | PET, high output | Spherical |
| Water-ring | Cut into water ring | Film, sticky material | Irregular |

**Strand pelletising is the standard, lowest-cost choice** for a plant of this size and handles PE/PP/PS well. Watch for strand breakage — the most common operational nuisance, usually caused by inconsistent melt temperature or moisture.

**Target pellet size: 2–4 mm.** Power: 15–35 kW.

---

### Stage 9 · Multi-cycle Reprocessing (Double / Triple)

This is a specific question in the brief and deserves a direct answer.

**What happens mechanically each cycle:**

Every heat history event causes **chain scission** (molecular weight drops) and, for polyolefins, some **chain branching/crosslinking**. Practical effects:

| Property | Direction each cycle | Typical magnitude per cycle |
|---|---|---|
| Melt Flow Index (MFI) | **Increases** (PE, PP) | +10–30% |
| Molecular weight | Decreases | −5–15% |
| Tensile strength | Decreases | −3–10% |
| Impact strength | **Decreases sharply** | −10–25% |
| Elongation at break | Decreases sharply | −15–30% |
| Colour | Yellows / greys | Cumulative |

**PET behaves differently and worse** — it degrades by hydrolysis, so intrinsic viscosity (IV) falls. Below ~0.70 dl/g it is unusable for bottles and only fit for fibre or strapping.

**Realistic mechanical recycling limits:**

| Polymer | Usable cycles | Limiting factor |
|---|---|---|
| HDPE | 4–6 | Impact strength, colour |
| PP | 3–5 | Oxidative degradation |
| LDPE/LLDPE | 4–6 | Film quality, gels |
| PS | 3–4 | Yellowing, brittleness |
| PET | 2–3 (mechanical) | IV loss |
| ABS | 2–3 | Butadiene phase degradation |
| PA | 2–3 | Hydrolysis |

**Does double/triple reprocessing add commercial value?**

**Generally no — as a deliberate strategy it destroys value.** Each extra pass costs ~₹8–12/kg in processing and knocks ₹3–8/kg off the selling price. You are paying to make the product worse.

Multi-pass processing is justified in only three cases:
1. **Homogenising** a very mixed input into a consistent grade a buyer will accept
2. **Compounding** — adding stabilisers, fillers, impact modifiers, or colour, which *adds* value
3. **Devolatilising** heavily contaminated material that failed first-pass QC

**Mitigation if reprocessing is unavoidable:** dose antioxidants (hindered phenol + phosphite, 0.1–0.3%), chain extenders for PET/PA, and blend 30–50% virgin resin to restore properties.

**Strategic answer: do not build a multi-pass business. Build a single-pass business with excellent sorting, and add a compounding line later** — that is where the margin genuinely is.

---

### Stage 10 · Quality Control

**Minimum viable lab (~₹4–6 lakh):**

| Test | Standard | Equipment | Frequency | Why |
|---|---|---|---|---|
| **Melt Flow Index** | ASTM D1238 | MFI tester ₹1.5–2.5 L | Every batch | The single most important spec buyers ask for |
| Moisture | — | Moisture analyser ₹0.6–1.2 L | Every batch | Predicts pellet defects |
| Density | ASTM D792 | Balance + kit ₹0.3 L | Weekly | Confirms polymer identity |
| Ash content | ASTM D5630 | Muffle furnace ₹0.8 L | Weekly | Filler/contamination |
| Tensile | ASTM D638 | UTM ₹3–6 L | Monthly | Optional early on |
| Colour | — | Visual / colorimeter | Every batch | Drives price |
| Contamination | — | Visual + sieve | Every batch | — |

**MFI is the commercial language of this industry.** Buyers specify a range (e.g. r-HDPE blow-moulding grade, MFI 0.3–0.8). Consistency matters more than any absolute value — a supplier who delivers MFI 0.5 ± 0.05 every time earns a premium over one who ranges 0.3–1.2.

---

# PART 2 — POLYMER COMPARISON

## 2.1 Master reference table

| Polymer | RIC | Density (g/cm³) | Melt temp (°C) | Process temp (°C) | Moisture sensitive | Shred size (mm) | Recyclability | Cycles | Flake ₹/kg | Pellet ₹/kg |
|---|---|---|---|---|---|---|---|---|---|---|
| **PET** | 1 | 1.34–1.39 | 250–260 | 260–285 | **Extreme** | 10–14 | Good (established) | 2–3 | 35–45 | 55–70 |
| **HDPE** | 2 | 0.94–0.96 | 130–137 | 180–220 | Low | 8–12 | **Excellent** | 4–6 | 32–42 | 45–58 |
| **PVC** | 3 | 1.30–1.45 | 160–210 | 160–185 | Moderate | 8–12 | Poor — HCl risk | 2–3 | 15–25 | 28–38 |
| **LDPE** | 4 | 0.91–0.93 | 105–115 | 160–190 | Low | 10–20 | Good | 4–6 | 25–35 | 38–48 |
| **LLDPE** | 4 | 0.91–0.94 | 120–125 | 180–200 | Low | 10–20 | Good | 4–6 | 26–36 | 40–50 |
| **PP** | 5 | 0.90–0.91 | 160–170 | 200–230 | Low | 8–12 | **Excellent** | 3–5 | 30–40 | 42–55 |
| **PS** | 6 | 1.04–1.07 | 210–249 | 190–220 | Moderate | 8–12 | Moderate | 3–4 | 22–32 | 35–45 |
| **ABS** | 7 | 1.04–1.07 | 200–220 | 210–240 | Moderate | 8–12 | Moderate | 2–3 | 45–60 | 65–85 |
| **PA (Nylon)** | 7 | 1.13–1.15 | 215–265 | 230–270 | **High** | 6–10 | Moderate | 2–3 | 55–75 | 85–120 |
| **PC** | 7 | 1.20–1.22 | 225–250 | 270–300 | **High** | 8–12 | Moderate | 2–3 | 60–85 | 90–130 |
| **PMMA** | 7 | 1.17–1.20 | 130–140 | 200–250 | Moderate | 8–12 | Good (depolymerisable) | 3–4 | 50–70 | 75–100 |
| **POM** | 7 | 1.41–1.42 | 165–175 | 190–210 | Moderate | 8–12 | Difficult — formaldehyde | 2 | 45–65 | 70–95 |
| **TPU** | 7 | 1.10–1.25 | 160–220 | 180–220 | **High** | 6–10 | Difficult | 2 | 60–90 | 95–140 |
| **EVA** | 7 | 0.92–0.95 | 60–100 | 120–160 | Low | 10–15 | Moderate — tacky | 2–3 | 30–45 | 45–65 |
| **TPE** | 7 | 0.90–1.20 | 120–200 | 170–210 | Moderate | 8–12 | Moderate | 2–3 | 40–60 | 60–90 |

*Prices are indicative July 2026 ranges for the Indian market and move weekly with virgin polymer prices. **Verify against current quotes before committing to any offtake contract.***

## 2.2 Recyclability tiers

**Tier A — mechanically recycle, strong market (focus here)**
HDPE, PP, PET, LDPE/LLDPE. Together these are 75–85% of municipal plastic. Established buyers, predictable pricing, forgiving processing.

**Tier B — mechanically recyclable, niche or lower value**
PS, ABS, PMMA, EVA, TPE. Worth processing if you get clean, segregated volume — ABS and PMMA carry high prices but arrive in small quantities.

**Tier C — requires chemical recycling or specialist handling**
PET below IV 0.70 (fibre only), PU, thermosets, multilayer laminates (MLP), heavily filled composites. **Do not attempt on a mechanical line.**

**Tier D — technically recyclable, commercially uneconomic at small scale**
PVC (corrosion and stabiliser cost), POM (formaldehyde emission), TPU (low volume, high moisture sensitivity), PC after multiple heat histories.

## 2.3 Never mix these

| Combination | Consequence |
|---|---|
| **PVC + anything** | HCl at process temperature — corrodes equipment, degrades batch |
| PET + PVC | Even trace PVC blackens PET; classic contamination failure |
| PET + polyolefins | Immiscible; PE/PP inclusions become failure points |
| PA + polyolefins | Immiscible without compatibiliser |
| POM + acidic polymers | Formaldehyde release, potential decomposition |
| Different-colour streams | Muddy grey output; kills price |

**PP + PE is the one exception** — partially compatible, widely blended in practice for low-spec applications, though with some property loss.

## 2.4 Contaminants and yield

| Feedstock | Common contaminants | Typical recovery |
|---|---|---|
| PET bottles | Labels (PP/PVC), caps (HDPE), glue, residue | 78–88% |
| HDPE containers | Labels, residue, non-HDPE caps | 82–90% |
| PP items | Metal inserts, labels, food residue | 80–88% |
| LDPE film | Sand, soil, moisture, paper | 60–75% |
| Agricultural film | Heavy soil, moisture, UV degradation | 50–65% |
| Mixed municipal | Everything | 55–70% |

---

# PART 3 — MACHINERY SELECTION

## 3.1 Indian vs imported

This is one of the clearest findings from the market research.

| | Indian manufactured | Chinese imported | European imported |
|---|---|---|---|
| **3 TPD complete line** | **₹55–75 lakh** | ₹90–140 lakh | ₹3–6 crore |
| Automation | Basic-medium | Medium-high | Very high |
| Energy efficiency | Moderate | Good | Excellent |
| Spares availability | **Excellent, local** | 3–8 week lead | 6–12 week lead |
| Service response | 1–3 days | Remote/agent | Agent only |
| Life expectancy | 10–15 yr | 8–12 yr | 20+ yr |

Indian machinery is quoted at roughly **₹10–15 lakh for a 400–800 kg/hr pelletiser** and complete recycling lines from ₹12 lakh upward, with manufacturers offering 50–800 kg/hr output ranges. Imported turnkey plants run **$400,000–$1,300,000+** (₹3.3–11 crore), where machinery is only 40–50% of total capex.

**Recommendation: Indian machinery, sourced from Ahmedabad/Rajkot (Gujarat) or Coimbatore.** At 3 TPD the energy-efficiency premium of imported equipment does not repay the capital difference or the spares risk. Kodagu's distance from any port or industrial hub makes local service response decisive.

## 3.2 Recommended 3 TPD configuration

| Equipment | Spec | Capacity | Power | Cost (₹L) |
|---|---|---|---|---|
| Sorting belt + platform | SS, 8-station | 600 kg/hr | 3 kW | 3.5 |
| Shredder (single shaft) | 400 mm rotor | 500 kg/hr | 30 kW | 9 |
| Granulator | Screen 10 mm | 400 kg/hr | 37 kW | 9 |
| Washing line | Friction + sink-float | 500 kg/hr | 25 kW | 24 |
| Spin dryer + hot air dryer | — | 500 kg/hr | 22 kW | 9 |
| Agglomerator *(if film)* | — | 300 kg/hr | 55 kW | 7 |
| **Extruder + pelletiser** | Single screw, vented, 33:1 | 400 kg/hr | 90 kW | 28 |
| Screen changer | Hydraulic, continuous | — | 2 kW | *incl.* |
| Conveyors, silos, hoppers | — | — | 6 kW | 7 |
| ETP | 15 m³/day | — | 5 kW | 9 |
| Lab (MFI, moisture, density) | — | — | 1 kW | 4 |
| **TOTAL** | | | **~276 kW** | **~110** |

*Connected load ~276 kW; expect running load 180–220 kW. Sanction a 300 kVA HT connection.*

---

# PART 4 — MARKET ANALYSIS

## 4.1 Demand picture

India's recycled polymer market is structurally supported by three forces:

1. **EPR obligations** under Plastic Waste Management Rules — brand owners must legally offset plastic placed on market, creating guaranteed demand for *certified* recycled material
2. **Mandatory recycled content** targets phasing in for rigid packaging
3. **Cost arbitrage** — recycled resin trades 25–45% below virgin

**Reference pricing (July 2026):** reprocessed granules quote from **₹38–55/kg** across suppliers, with premium and engineering grades reaching ₹100/kg. Indian Oil now publishes formal **recyclate price lines** (r-HDPE, r-PP) alongside virgin polymer — a meaningful signal that recycled resin has become a mainstream traded commodity rather than an informal-sector product.

## 4.2 Buyer segments for Kushalnagar

| Segment | Location | Polymer wanted | Price position | Access |
|---|---|---|---|---|
| **Irrigation pipe makers** | Mysuru, Hassan | r-HDPE, r-PP | Mid | **Strong — 90 km** |
| Moulded furniture | Mysuru, Bengaluru | r-PP | Mid | Good |
| Woven sacks / raffia | Mysuru, Mandya | r-PP | Mid-low | Good |
| Automotive tier-2 | Bengaluru | r-PP, r-ABS | **High** | Moderate — 250 km |
| Construction (pallets, boards) | Regional | Mixed | Low-mid | Good |
| Fibre / textile | Tamil Nadu | r-PET | Mid | Weak — distance |
| **EPR obligated brands** | Pan-India | Certified any | **Premium** | **Via CPCB portal** |

**The EPR channel deserves particular attention.** A CPCB-registered recycler generates certificates that obligated brand owners must purchase. This converts a commodity sale into a compliance sale, at ₹1–3/kg on top of material value. It requires registration and disciplined GST e-invoice documentation — the paperwork *is* the revenue.

## 4.3 Highest-margin opportunities

Ranked by realistic margin for a new entrant:

1. **Clean single-polymer r-HDPE / r-PP pellets to pipe and moulding** — reliable, ₹45–55/kg
2. **EPR-certified material** — same product, compliance premium
3. **Compounded grades** (colour-matched, filled, stabilised) — ₹60–90/kg, requires a compounding line
4. **r-ABS / engineering plastics** — ₹65–85/kg but sporadic supply
5. Commodity mixed pellets — ₹35–42/kg, thin margin, high competition

---

# PART 5 — LOCATION ASSESSMENT

## 5.1 Kushalnagar scored

| Factor | Rating | Comment |
|---|---|---|
| **Local feedstock** | **Weak** | 0.63 TPD from town — the binding constraint |
| District feedstock | Moderate | ~2.5 TPD with Madikeri, Virajpet, Somwarpet, hotels |
| Tourism waste stream | **Good** | 45.7 lakh visitors 2024; 2,300 homestays, 150 hotels — PET/HDPE rich |
| Industrial scrap | **Weak** | No industrial cluster in Kodagu |
| Scrap dealer network | Moderate | Informal aggregators present, thin |
| Road access | **Good** | NH-275 Mysuru–Madikeri corridor |
| Rail | Weak | Nearest railhead Mysuru (~90 km) |
| Port | Weak | Mangaluru ~150 km |
| Labour availability | Moderate | Available; skilled extrusion operators must be brought in |
| Power reliability | Moderate | HT available; DG backup advisable |
| **Water** | **Good** | Cauvery adjacency — but see compliance |
| **Environmental sensitivity** | **High risk** | Cauvery proximity; KSPCB scrutiny documented |
| Land cost | **Good** | Cheaper than Mysuru/Bengaluru |
| Buyer proximity | Moderate | Mysuru 90 km is the anchor market |
| Government incentives | Good | Karnataka MSME + industrial policy |

## 5.2 Comparison with alternatives

| Location | Feedstock | Buyers | Land cost | Labour | Compliance ease | Overall |
|---|---|---|---|---|---|---|
| **Kushalnagar** | **Weak-Mod** | Moderate | **Low** | Moderate | **Difficult** | **Viable at 3 TPD** |
| **Mysuru** | **Strong** | **Strong** | Medium | Good | Moderate | **Best pure economics** |
| Mangaluru | Strong | Good | Medium-high | Good | Moderate | Good, export access |
| Hassan | Moderate | Moderate | Low | Moderate | Easier | Comparable |
| Bengaluru | **Very strong** | **Very strong** | **High** | **Strong** | Competitive/crowded | Best market, worst cost |

**The honest verdict:** on pure commercial logic, **Mysuru is the better site** — more feedstock, closer buyers, better labour, easier compliance.

Kushalnagar wins only if the project's purpose includes **local waste management, Kodagu employment, and keeping plastic out of the Cauvery catchment** — i.e. if it is a municipal-development project as much as a business. Given this study sits inside a broader Kushalnagar SWM programme, that is likely the actual objective, and it is a legitimate one. But it should be stated openly rather than disguised as pure commercial advantage.

## 5.3 Compliance requirements

**Non-negotiable before commissioning:**

| Requirement | Authority | Notes |
|---|---|---|
| Consent to Establish (CTE) | KSPCB | Before construction |
| Consent to Operate (CTO) | KSPCB | Before production; renewable |
| **Recycler registration** | **CPCB / KSPCB** | **Gate to EPR revenue** |
| EPR portal registration | CPCB | Certificate generation |
| Factory licence | Dept. of Factories | — |
| Fire NOC | Fire & Emergency Services | — |
| **ETP + discharge consent** | **KSPCB** | **Critical given Cauvery** |
| Hazardous waste authorisation | KSPCB | For sludge/reject disposal |
| GST + MSME (Udyam) | — | Udyam unlocks subsidies |

**Environmental caution specific to this site:** Kodagu's environmental profile and the documented KSPCB enforcement against Cauvery discharge mean an under-specified ETP is the single fastest route to plant closure. Budget for **zero liquid discharge ambition** even if not initially mandated.

---

# PART 6 — STRATEGIC RECOMMENDATIONS

## 6.1 The eight decisions

**1 · Optimal capacity: 3 TPD.**
The model is unambiguous. 1 TPD returns 7.8% IRR with negative NPV — sub-scale, the fixed costs of compliance, lab and supervision don't amortise. 5 and 10 TPD show better returns but the feedstock check flags shortfalls of 1.9 and 6.9 TPD respectively. **Build 3 TPD on a site laid out for 5.**

**2 · Polymers: HDPE and PP first, PET second, nothing else initially.**
HDPE and PP are the highest-volume, most forgiving, best-supported streams, and both sell into Mysuru pipe and moulding buyers 90 km away. Add PET only when a dedicated hot-wash and desiccant drying line is justified. **Exclude PVC entirely** — it is the one polymer that can destroy your equipment.

**3 · Pellets, not flakes.**
Pelletising adds ~₹26 lakh/year EBITDA at 3 TPD against roughly ₹28 lakh of extra machinery — payback inside 14 months. Flakes are the fallback if capital is constrained, not the strategy.

**4 · Do not build a multi-pass reprocessing business.**
Each additional cycle costs ₹8–12/kg and reduces value ₹3–8/kg. Invest that capital in **sorting quality** instead — a clean single-polymer stream is worth more than any amount of reprocessing sophistication.

**5 · Register with CPCB as a recycler on day one.**
EPR credits at ₹2/kg contribute ~₹13.5 lakh/year at 3 TPD — roughly a quarter of EBITDA — for administrative effort rather than capital. Unregistered, that line is zero.

**6 · Contract feedstock before ordering machinery.**
This is the same lesson as the biogas workstream, and it is the dominant failure mode in Indian recycling. Secure 60%+ of 3 TPD on standing agreements — TMC MRF output, Madikeri/Virajpet/Somwarpet municipal contracts, and a hotel/homestay association tie-up — *before* capital is committed.

**7 · Over-specify the ETP.**
Cauvery adjacency plus documented KSPCB enforcement makes effluent the highest-probability shutdown risk.

**8 · Price discipline over operational efficiency.**
The sensitivity analysis is emphatic: pellet price and scrap cost swing EBITDA from ₹4 lakh to ₹104 lakh. Electricity tariff — doubled from ₹6 to ₹10/kWh — moves it only from ₹59 lakh to ₹47 lakh. **Hire a good commercial manager before optimising the power bill.**

## 6.2 Risk register

| Risk | Severity | Mitigation |
|---|---|---|
| **Feedstock shortfall** | **Critical** | Contract before commissioning; design for 3 not 5 TPD |
| **Pellet price collapse** | **Critical** | At ₹35/kg EBITDA falls to ₹4L. Diversify buyers; pursue EPR premium |
| Scrap price inflation | High | At ₹20/kg EBITDA falls to ₹20L. Long-term supply agreements |
| KSPCB non-compliance | High | Over-specified ETP; monthly monitoring |
| PVC contamination | High | Sink-float + trained sorters; reject suspect loads |
| Low utilisation | Moderate | At 50% EBITDA is ₹36L — survivable but thin |
| Power tariff | **Low** | Second-order; do not over-engineer for this |
| Machinery downtime | Moderate | Indian machinery, local spares, ₹3L spares float |

## 6.3 Phased roadmap

**Phase 0 — Pre-investment (Months 0–6)**
Feedstock contracts, waste characterisation of actual Kodagu plastic, KSPCB CTE, CPCB recycler registration, land acquisition, buyer LOIs from Mysuru pipe manufacturers.
*Gate: do not proceed without 2 TPD contracted.*

**Phase 1 — Core plant (Months 6–18)**
3 TPD line: sorting, shredding, granulating, washing, drying, extrusion, pelletising. HDPE and PP only. CAPEX ₹163 lakh net.
*Target: 75% utilisation, ₹54 lakh EBITDA by Month 24.*

**Phase 2 — Quality & margin (Months 18–36)**
Add compounding (masterbatch dosing, filler, stabiliser), colour sorting, expanded lab. Move from commodity pellets at ₹45/kg toward specified grades at ₹60–75/kg. Add PET line if hotel-sector supply justifies it.

**Phase 3 — Integration (Months 36–60)**
Downstream product manufacture — pipes, pallets, boards, furniture components — capturing conversion margin rather than selling resin. This is where the business becomes genuinely defensible, and where the 5 TPD site layout gets used.

---

## Verification checklist before committing capital

These figures are modelled, not measured. Confirm each before investment:

- [ ] **Waste characterisation study** — actual polymer split of Kodagu plastic (the 10% plastic fraction and its composition are estimates)
- [ ] **Three machinery quotations** from Indian suppliers against the Part 3 specification
- [ ] **Written pellet offtake indications** from at least two Mysuru buyers with price and MFI spec
- [ ] **Scrap procurement rates** confirmed with local aggregators — ₹15/kg is indicative
- [ ] **Karnataka HT industrial tariff** current rate and demand charges
- [ ] **KSPCB pre-consultation** on ETP specification for a Cauvery-adjacent site
- [ ] **CPCB recycler registration** process and timeline confirmed
- [ ] **Land availability and cost** at Kushalnagar industrial locations
- [ ] **Current Karnataka MSME capital subsidy** percentage and eligibility

---

*Prices, tariffs and incentive rates are indicative for mid-2026 and move continuously. All financial outputs derive from the accompanying Excel model — change the assumptions there and every figure recalculates. This study is a decision-support document, not an investment recommendation.*
