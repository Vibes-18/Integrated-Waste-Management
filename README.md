# Integrated-Waste-Management

Interactive dashboards and maps to help visualize waste related problems in the town of Kodagu, Karnataka.

Technical and commercial deliverables for the Integrated Solid Waste Management programme for **Kushalnagar Town Municipal Council (TMC)**, Kodagu district, Karnataka — prepared under an EPMC (Engineering, Procurement & Management Consultant) engagement.

---

## Repository contents

### `docs/` — Technical reference documents
- **Anaerobic_Digestion_Technical_Reference.md** — AD science, operating envelope (FOS/TAC, OLR, HRT/SRT), commissioning, troubleshooting, and a vendor-interrogation checklist.
- **Plastic_Recycling_Feasibility_Kushalnagar.md** — Full feasibility: process train, polymer comparison, machinery selection, market and location analysis, phased strategy.
- **Waste_Process_Flow_and_Operating_Instructions.md** — Stage-by-stage waste movement (gate → digester → digestate) plus a do's-and-don'ts operating discipline.

### `models/` — Financial models (Excel)
- **Kushalnagar_SWM_Financial_Model.xlsx** — Integrated SWM model: 9 sheets (Dashboard, Assumptions, Waste Profile, Revenue, CAPEX, OPEX, Scenarios, Cashflow 10Y). NPV / IRR / payback / cost-recovery with ramped scenarios.
- **Kushalnagar_Plastic_Recycling_Model.xlsx** — Plastic recycling model: 7 sheets, four capacity scenarios (1 / 3 / 5 / 10 TPD) with a live feedstock-adequacy check and sensitivity analysis.

### `tools/` — Self-hosted interactive HTML
- **kushalnagar_waste_simulator.html** — Interactive decision-support simulator (feature toggles, population and composition sliders, scrap-rate inputs, live KPIs and charts).
- **SWM_Financial_Model_Glossary.html** — Searchable glossary of every term used in the financial model.
- **Model_Logic_and_Formula_Reference.html** — Logic-flow charts and formula walkthroughs for the simulator and the integrated financial model.

### `presentation/`
- **Kushalnagar_SWM_Presentation.pptx** — Programme pitch deck (waste composition, infrastructure gap matrix, technology-choice evidence, financial snapshot).

### `assets/` — Generated figures
- Waste composition, infrastructure gap matrices, BOCR technology matrix, and cross-study comparison images used in the deck.

---

## Data status

Figures in these deliverables are **working estimates pending verification** unless stated otherwise, and are badged as such inside each file (e.g. "PROPOSED ESTIMATE", `[VERIFY]`). Key items still to be confirmed with the TMC include the household count and daily tonnage, the ward-level waste characterisation, and current statutory/incentive rates. Do not treat any figure here as final for procurement or tender without that verification.

---

## Notes
- The HTML tools are self-contained; the simulator loads Chart.js and fonts from a CDN, so it needs an internet connection to render its charts.
- Excel models are formula-driven — change the Assumptions sheet and the rest recalculates.
