# UltraTech Cement: Operations, Supply Chain & Logistics — Theoretical Notes
## Comprehensive Framework Reference for MBA OSCM & Interview Preparation

*Extracted and systematized from the UltraTech Cement Case Study (FY21–Q2 FY27)*

---

## TABLE OF CONTENTS

1. [Strategic Frameworks](#1-strategic-frameworks)
2. [Facility Location & Network Design](#2-facility-location--network-design)
3. [Manufacturing Operations & Capacity Management](#3-manufacturing-operations--capacity-management)
4. [Procurement & Inbound Supply Chain](#4-procurement--inbound-supply-chain)
5. [Outbound Logistics & Distribution](#5-outbound-logistics--distribution)
6. [Inventory Management & Working Capital](#6-inventory-management--working-capital)
7. [Digital Supply Chain & Operations Research](#7-digital-supply-chain--operations-research)
8. [Sustainability & Green Logistics](#8-sustainability--green-logistics)
9. [Risk Management & Strategic Decision Making](#9-risk-management--strategic-decision-making)
10. [Key Formulas & Calculation Templates](#10-key-formulas--calculation-templates)

---

## 1. STRATEGIC FRAMEWORKS

### 1.1 Porter's Generic Strategies in Commodity Markets
| Strategy | Applicability to Cement | Why Cost Leadership Wins |
|----------|------------------------|--------------------------|
| **Cost Leadership** | ✅ Primary | Undifferentiated product; price-taker market; scale & logistics = moat |
| **Differentiation** | ⚠️ Limited | Brand (UltraTech), UBS retail, technical support — but margins capped |
| **Focus/Niche** | ❌ Not viable | Volume game; high fixed costs require mass throughput |

**Key Insight:** In cement, **logistics cost (20–30% of total cost)** IS the competitive strategy. The firm with lowest landed cost at dealer wins.

### 1.2 Value-to-Weight Ratio & Supply Chain Design
```
Value-to-Weight Ratio = Selling Price (₹/tonne) / Weight (1 tonne)
Cement: ~₹5,000–6,000/tonne → LOW ratio
Electronics: ~₹500,000/tonne → HIGH ratio
```

**Implications (Weber / Transport Economics):**
- Transport cost dominates Total Landed Cost (TLC)
- Production must locate near raw material (limestone) OR demand center
- Long-haul finished goods movement economically prohibitive beyond 300–400 km
- **Network design = resolve the "mine vs. market" location trade-off**

### 1.3 The Commodity Supply Chain Trilemma
> **You can optimize only TWO of three:**
> 1. **Low Production Cost** → Mine-mouth integrated plants
> 2. **Low Distribution Cost** → Market-adjacent grinding units
> 3. **High Service Level (Availability)** → Dense depot/dealer network

**UltraTech's Resolution:** Split Manufacturing (Integrated + Grinding) + Direct Dispatch (61%) + UBS Pull System

---

## 2. FACILITY LOCATION & NETWORK DESIGN

### 2.1 Weber's Industrial Location Theory (1909)
**Objective:** Minimize weighted transport cost
```
Minimize Σ (Weightᵢ × Distanceᵢ × Rateᵢ)
```
**Cement as Weight-Losing Industry:**
- 1.6 tonnes limestone → 1 tonne clinker (37.5% weight loss in kiln)
- 1 tonne clinker + 0.2–0.35 tonnes additives → 1.2 tonnes cement
- **Optimal:** Clinker at mine (weight loss absorbed locally); Cement grinding at market

### 2.2 Network Topology Models

| Topology | Structure | Cement Application |
|----------|-----------|-------------------|
| **Hub-and-Spoke** | Central hub → spokes | Integrated Units = Hubs (clinker); Grinding Units = Spokes (cement) |
| **Point-to-Point** | Direct plant→market | Direct dispatch (61% volume): Plant → Dealer/Site |
| **Hybrid (UltraTech)** | Hub-spoke + direct + cross-dock | Clinker rail hub→spoke; Cement direct + depot cross-dock + coastal |

### 2.3 Facility Types & Strategic Roles

| Node Type | Economic Logic | Location Driver | UltraTech Count (Sep 2026) |
|-----------|----------------|-----------------|----------------------------|
| **Integrated Unit** | Scale economies in pyro-processing; captive limestone & power | Limestone deposit + coal/petcoke logistics | 34–35 |
| **Split Grinding Unit (SGU)** | Blending savings (fly ash/slag); proximity to demand | Thermal power plants (fly ash) / Steel plants (slag) / Urban demand | 36–37 |
| **Bulk Terminal / Jetty** | Coastal shipping economics; rail-sea-road multimodal | Port access + hinterland rail connectivity | 7–10 |
| **RMC Plant** | Downstream integration; captive demand; higher margin | Urban construction clusters | 465+ |
| **Depot (Mother/Satellite)** | Risk pooling; break-bulk; last-mile | Demand density + rail/road access | ~420 total |

### 2.4 Integrated-to-Grinding Ratio (~1:1)
**Strategic Significance:** Decouples **clinker economics** (scale, mine life, 30+ yr horizon) from **cement economics** (blending, lead distance, 5–10 yr demand shifts).
- New Integrated Unit → 2–3 new SGUs in deficit markets
- Clinker rail circuit (600–900 km) fixed; cement road circuit (150–300 km) flexible

---

## 3. MANUFACTURING OPERATIONS & CAPACITY MANAGEMENT

### 3.1 Production Strategies: Chase vs. Level

| Strategy | Description | Cement Application |
|----------|-------------|-------------------|
| **Level Production** | Constant output; inventory absorbs demand variance | Clinker: kilns run steady (high fixed cost, hard to stop/start) |
| **Chase Production** | Output varies with demand | Cement grinding: flexible, lower fixed cost; follows seasonal demand |
| **Hybrid (UltraTech)** | Clinker = Level (with planned monsoon shutdowns); Cement = Chase | Clinker storage buffers the chase; Grinding ramps Q3/Q4 post-monsoon |

### 3.2 Capacity Utilization Economics
```
Fixed Cost Absorption = Total Fixed Cost / Actual Output
```
- Cement: High fixed cost (kiln ₹3,000–4,000 Cr/unit; grinding ₹500–800 Cr/unit)
- **Every 1% utilization ≈ ₹40–50 Cr EBITDA** (at UltraTech scale)
- Target: 80%+ kiln utilization; 75%+ cement utilization
- Monsoon (Q2) dip managed via planned maintenance

### 3.3 Clinker-to-Cement Ratio (Blending Ratio) — The Profit Lever
| Cement Type | Clinker Factor | Additives | BIS Limit | Variable Cost Impact |
|-------------|----------------|-----------|-----------|---------------------|
| **OPC (Ordinary Portland)** | 0.95 | Gypsum 5% | — | Baseline (highest cost) |
| **PPC (Portland Pozzolana)** | 0.65–0.75 | Fly ash 25–35% | ≤35% fly ash | **~₹300/t cheaper than OPC** |
| **PSC (Portland Slag)** | 0.35–0.50 | Slag 50–65% | ≤65% slag | **~₹500/t cheaper than OPC** |
| **Composite** | 0.55–0.65 | Fly ash + Slag | Varies | Intermediate |

**UltraTech Blended Share >85%** → **Avg. Clinker Factor ~0.64** (vs. OPC 0.95)
- **Clinker Multiplier Effect:** 1 tonne clinker saved → 1/0.64 = 1.56 tonnes extra blended cement

### 3.4 Energy & Alternative Fuel (AFR)
| Metric | Definition | UltraTech (FY26) | Target 2030 |
|--------|------------|------------------|-------------|
| **Thermal Substitution Rate (TSR)** | % of thermal energy from waste | 7.5% | 15% |
| **Alternative Fuel & Raw Material (AFR)** | Waste co-processed in kiln | 3.6 MT/yr | — |
| **Specific Heat Consumption** | kcal/kg clinker | 725 | <720 (world-class) |
| **Green Power Share** | RE + WHRS / Total power | 27% | 50% |

**AFR Economics:** Waste often has **negative cost** (tipping fee received) + replaces petcoke/coal → **double benefit**

---

## 4. PROCUREMENT & INBOUND SUPPLY CHAIN

### 4.1 Kraljic Portfolio Matrix — Cement Application

| Quadrant | Supply Risk | Profit Impact | Cement Items | Strategy |
|----------|-------------|---------------|--------------|----------|
| **Strategic** | High | High | Limestone (captive), Coal/Petcoke, Rail wagons | Vertical integration, long-term contracts, asset ownership |
| **Leverage** | Low | High | Gypsum, Packaging bags, Refractories | Competitive bidding, volume consolidation, multi-sourcing |
| **Bottleneck** | High | Low | Specialty additives, Imported petcoke (port constraints) | Supply assurance, buffer stock, relationship management |
| **Routine** | Low | Low | MRO, Lubricants, Office supplies | Catalog purchasing, e-procurement, standardization |

### 4.2 Make-vs-Buy Decision Framework (Transaction Cost Economics)
**Internalize (Make) when:**
- Asset specificity HIGH (limestone mines, captive power plants, rail rakes)
- Transaction frequency HIGH (daily coal, hourly clinker movement)
- Opportunism risk HIGH (single-source rail, regulatory captivity)

**Outsource (Buy) when:**
- Commodity markets exist (coal, fly ash, slag, bags)
- Low asset specificity (trucking, MRO)
- Scale not justified (specialty chemicals)

### 4.3 Inbound Material Flow — Key Metrics

| Input | Volume (FY26) | Sourcing Strategy | Logistics Mode |
|-------|---------------|-------------------|----------------|
| **Limestone** | ~240 MT | 100% Captive leases (34+ mines) | Conveyor / Dumper (pit-to-plant) |
| **Coal/Petcoke** | 18–20 MT | 60% Import petcoke, 30% Domestic coal, 10% AFR | Ship → Port → Rail/Road → Plant |
| **Fly Ash (PPC)** | ~29 MT | MoUs with NTPC/State Gencos (waste) | Rail (dedicated circuits to SGUs) |
| **Slag (PSC)** | ~10 MT | JSW, SAIL, Tata Steel linkages | Rail (rake circuits to grinding units) |
| **Gypsum** | 5–6 MT | 50% Domestic, 50% Imported (Oman/Iran) | Rail / Coastal |
| **Clinker (Inter-unit)** | ~50 MT | Integrated → Grinding units | **Rail >90%** (25 dedicated rake circuits) |

### 4.4 Supply Chain Finance (SCF) Mechanics
```
DPO Extension via SCF:
1. UltraTech approves supplier invoice
2. Supplier uploads to platform (RXIL/M1xchange)
3. Bank pays supplier early at <8% (vs. 12% WC cost)
4. UltraTech pays bank at original due date (165+ days)
```
**Result:** Supplier gets cheap liquidity; UltraTech extends DPO without relationship damage.

---

## 5. OUTBOUND LOGISTICS & DISTRIBUTION

### 5.1 Total Landed Cost (TLC) Framework
```
TLC = Production Cost + Freight + Handling + Inventory Carrying + Stockout Cost + Admin
```
**Cement TLC Breakdown (Typical):**
- Production: 25–30%
- **Freight: 60–70%** ← Dominant
- Inventory/Handling/Stockout: <5%

**Optimization = Minimize (Production + Freight) JOINTLY** → Network design decision, not transport mode decision alone.

### 5.2 Dispatch Architecture & Economics

| Dispatch Mode | Volume Share | Avg Lead | Cost (₹/t) | Economics |
|---------------|--------------|----------|------------|-----------|
| **Direct: Plant → Dealer/Site** | 61% | 250–300 km | ~₹950 | Full truckload (25t); no handling; 30% cheaper than depot route |
| **Cross-dock: Plant → Depot → Dealer** | 25% | 350–450 km | ~₹1,300 | Depot dwell <3 days; milk-run to long-tail |
| **Coastal: Plant → Terminal → Rail/Road** | 12% | 500–800 km | ~₹1,100 | Ship (lowest ₹/t-km) + rail/road last mile |
| **Export/Neighbor** | 2% | N/A | N/A | Nepal, Bangladesh, Sri Lanka |

**Direct Dispatch Trigger:** Dealer indent ≥ 18t (full truck) → Auto-assigned via portal.

### 5.3 Intermodal Transport Economics

| Mode | Cost (₹/t-km) | Min Volume | Flexibility | Best For |
|------|---------------|------------|-------------|----------|
| **Road** | ~2.2 | 25t (truck) | Very High | <300 km; first/last mile; variable demand |
| **Rail** | ~0.75 | 2,600t (rake) | Low | >500 km line-haul; stable high-volume lanes |
| **Sea/Coastal** | ~0.40 | 30,000t (vessel) | Very Low | Coastal corridors (Gujarat→Kerala, AP→TN) |

**Modal Shift Value:** 1% shift Road→Rail = **~₹180 Cr/yr savings** at 145 MT volume.

### 5.4 Push-Pull Boundary Design
```
PUSH (Forecast-Driven)          →          PULL (Demand-Driven)
Plant → Depot (Rake planning)   →          Depot → Dealer (Daily indent)
7–10 day horizon                →          <24 hr response
```
- **Decoupling Point:** Depot (Mother Depot)
- **UBS Stores** extend pull to retail: POS data → Depot ROP adjustment

### 5.5 Lead Distance — The Master Lever
```
Logistics Cost ≈ Base Rate × Lead Distance + Fixed Handling
```
- UltraTech: 439 km (FY21) → 358 km (Q2 FY27) = **18.5% reduction**
- **Every 10 km reduction ≈ ₹25–30/t savings**
- Achieved via: **Network Densification** (new SGUs at demand centers), not plant relocation

---

## 6. INVENTORY MANAGEMENT & WORKING CAPITAL

### 6.1 Inventory Fundamentals for Cement

| Concept | Formula | Cement Nuance |
|---------|---------|---------------|
| **Safety Stock (SS)** | SS = Z × σ<sub>d</sub> × √L (demand) OR Z × d<sub>avg</sub> × σ<sub>L</sub> (lead time) | σ<sub>d</sub> high (monsoon -30%); σ<sub>L</sub> low (rail reliable) → SS driven by demand |
| **Reorder Point (ROP)** | ROP = d<sub>avg</sub> × L + SS | Depot: 3–5 days; Dealer: 7–10 days |
| **FIFO / FEFO** | Mandatory for perishable | Shelf life 90 days (BIS); Strength loss 10–15% at 60 days if humid |
| **Risk Pooling** | Centralized SS = ΣSS<sub>i</sub> / √n | Fewer large depots (15k t) vs many small (3k t) → 30% less total SS |

### 6.2 Depot Network Design — Inventory Positioning

| Depot Type | Count | Capacity | Replenishment | Cover | Role |
|------------|-------|----------|---------------|-------|------|
| **Mother Depot (Rail-fed)** | ~120 | 25–40k t | Rail rake (2,600t) | 7–10 days | Bulk receipt; feed satellites + direct dealers |
| **Satellite Depot (Road-fed)** | ~300 | 5–15k t | Road from Mother | 3–5 days | Last-mile; milk-run origin |
| **Bulk Terminal Depot** | 7–10 | 50–100k t | Ship/Barge (30–50k t) | 10–15 days | Coastal receipt; hinterland distribution |

### 6.3 ABC-XYZ Segmentation for Cement

| Class | Volume | Variability | Products | Policy |
|-------|--------|-------------|----------|--------|
| **AX** | High | Stable | OPC/PPC 50kg (top SKUs) | VMI with top 500 dealers |
| **BX** | Medium | Variable | PSC, Composite | Min-Max auto-replenishment via portal |
| **CZ** | Low | Erratic | White, Putty, WeatherPlus | Central warehouse + direct courier |

### 6.4 Cash Conversion Cycle (CCC) — Negative CCC Mastery
```
CCC = DIO + DSO − DPO
```
| Metric | UltraTech FY26 | Industry Avg | How UltraTech Wins |
|--------|----------------|--------------|-------------------|
| **DIO (Inventory Days)** | 37 | 50–70 | 61% direct dispatch; depot dwell <3 days; RMC captive = zero inventory |
| **DSO (Debtor Days)** | 21 | 30–45 | UBS pull accelerates collection; Non-trade advance/LC; Bad debt 0.11% |
| **DPO (Creditor Days)** | 165 | 90–120 | Fuel 60–90d; Rail 30d; Power 60–90d; Bags VMI 60d; Capex retention 12m; SCF platforms |
| **CCC** | **−107 days** | −20 to +20 | **Self-funding growth** |

**Financial Impact:**
- CCC advantage vs peer (+15 days) = 122 days
- Capital freed = Revenue × (122/365) = ₹68,000 Cr × 0.334 = **₹22,700 Cr**
- Annual benefit @ 9% WACC = **₹2,040 Cr** (≈15% of EBITDA)

---

## 7. DIGITAL SUPPLY CHAIN & OPERATIONS RESEARCH

### 7.1 Control Tower Maturity Model
| Level | Name | Capability | UltraTech Status |
|-------|------|------------|------------------|
| 1 | Visibility | Track & trace | ✅ GPS 100% fleet |
| 2 | Diagnostics | Root cause alerts | ✅ Exception management |
| 3 | Predictive | Forecast + simulate | ✅ ML demand sensing; Digital Twin |
| 4 | Prescriptive | Autonomous decisions | 🔄 Daily re-optimization (target) |

### 7.2 The Transportation Problem (Linear Programming)
**Classic Formulation:**
```
Minimize Σᵢ Σⱼ (Cᵢⱼ × Xᵢⱼ)
s.t. Σⱼ Xᵢⱼ ≤ Sᵢ  (Supply capacity)
     Σᵢ Xᵢⱼ ≥ Dⱼ  (Demand fulfillment)
     Xᵢⱼ ≥ 0
```

**UltraTech's Enhanced MILP (Monthly Network Optimization):**
- **Variables:** 35 plants × 400 markets × 3 modes = 42,000+
- **Constraints:** Plant capacity, market demand, rail min. load, coastal eligibility, vessel schedule
- **Multi-period:** 13-week rolling horizon
- **Coupled flows:** Clinker (Integrated→Grinding) + Cement (Plant→Market) jointly optimized
- **Solver:** Gurobi/CPLEX on Azure; runs monthly + weekly rake scheduling + daily truck dispatch

### 7.3 Digital Stack Architecture

| Layer | Platform | Key Metrics |
|-------|----------|-------------|
| **TMS** | Project 'Saksham' | 15,000+ trucks GPS; 35% backhaul (vs 15% avg); ₹150–200 Cr/yr savings |
| **YMS** | Auto-gate (ANPR), weighbridge, bay allocation | Gate-to-gate <45 min (vs 3–4 hr); Throughput +40%; Demurrage ↓85% |
| **Dealer Portal** | 'UltraTech Connect' | 95%+ adoption; Indent-to-dispatch <24 hr; Latency <4 hr |
| **Supplier Portal** | 'Saksham Supplier' | Invoice processing <2 days; 3-way match >90% |
| **Network Optimizer** | Custom MILP | Lead distance ↓81 km; Logistics cost ↓9% |
| **Demand Forecasting** | XGBoost/LightGBM on Snowflake | MAPE 7.2% (depot-week); Stockout ↓60%; SS ↓15% |
| **Digital Twin (Kiln)** | 'Digital Kiln' — 2,000+ sensors | Sp. Heat ↓10 kcal/kg; AFR ↑270 bps; Downtime ↓35% |

### 7.4 Demand Sensing & Forecasting
**Features:** Dealer history, weather, govt capex, cement price, competitor activity, festive calendar
**Horizon:** 1–4 weeks (depot-level weekly)
**Output:** ROP adjustment → Plant dispatch commitment
**Accuracy:** MAPE <8% at depot level

---

## 8. SUSTAINABILITY & GREEN LOGISTICS

### 8.1 GHG Protocol Scopes — Cement Context
| Scope | Sources | UltraTech Focus |
|-------|---------|-----------------|
| **Scope 1** | Kiln calcination (60%), Fuel combustion (30%), Own fleet | AFR (TSR 7.5%→15%), Green power, Kiln efficiency |
| **Scope 2** | Purchased electricity | RE + WHRS (27%→50%) |
| **Scope 3 Cat 4** | Upstream transport (clinker rail/sea) | Rail optimization, coastal shipping |
| **Scope 3 Cat 9** | Downstream transport (cement to dealer) | **Primary focus:** EV fleet, rail shift, lead distance |

### 8.2 Circular Economy in Cement
| Waste Stream | Circular Role | Volume (FY26) | Benefit |
|--------------|---------------|---------------|---------|
| **Fly Ash** | Raw material (PPC) | 29 MT | Zero cost + avoids landfill |
| **Slag** | Raw material (PSC) | 10 MT | Zero cost + avoids landfill |
| **MSW (RDF/SRF)** | Fuel (AFR) | 1.8 MT | Negative cost (tipping fee) |
| **Hazardous Waste** | Fuel + Raw mix | 0.6 MT | Negative cost |
| **Biomass/Agri-residue** | Fuel (carbon neutral) | 0.9 MT | Carbon neutral |
| **Tyres (TDF)** | Fuel (high CV) | 0.3 MT | Petcoke replacement |

### 8.3 Fleet Transition — TCO Analysis (7-Year, 40t GVW, 1.5L km/yr)

| Powertrain | Capex (₹L) | Energy (₹/km) | Maint (₹/km) | Driver+Ins (₹/km) | 7-Yr TCO (₹Cr) | Status |
|------------|------------|---------------|--------------|-------------------|----------------|--------|
| **Diesel** | 35 | 52 | 8 | 12 | **1.28** | Baseline |
| **CNG** | 42 | 38 | 7 | 12 | **1.15** | Urban/short-haul |
| **LNG** | 55 | 40 | 9 | 12 | **1.18** | **Long-haul leader** (1,000 km range) |
| **Battery EV** | 120 | 18 | 4 | 10 | **1.22** | **Parity achieved** (subsidies); scaling |

**Critical Insight:** EV parity **requires** route redesign (dedicated 200–300 km loops, opportunity charging, depot dwell <1 hr). Network must be redesigned for the asset.

### 8.4 Key ESG Metrics & Targets
| Metric | FY26 | Q2 FY27 | 2030 Target |
|--------|------|---------|-------------|
| Net CO₂ Intensity (kg/t) | 515 | ~510 | <450 (SBTi) |
| Thermal Substitution Rate | 7.5% | 7.8% | 15% |
| Green Power Share | 27% | 28% | 50% |
| Clinker Factor | 0.64 | 0.63 | 0.60 |
| Green Fleet (CNG+LNG+EV) | 450 | 600+ | 5,000+ |
| Rail Share (Downstream) | 23% | 21% | 30%+ (DFC) |

---

## 9. RISK MANAGEMENT & STRATEGIC DECISION MAKING

### 9.1 Supply Chain Risk Matrix (Likelihood × Impact)

| Risk | Likelihood | Impact (₹Cr/yr) | Mitigation | Residual |
|------|------------|-----------------|------------|----------|
| Diesel Price Volatility | High | 500–800 | Lead distance ↓; CNG/LNG/EV; Rail maxout | Medium |
| Rail Wagon/Path Constraint | High | 300–500 | Owned wagons (1,200+); LTA; DFC monitoring | **High** |
| Regional Overcapacity/Price Wars | Medium | 400–600 | Cost leadership; Brand (UBS); Flexible network | Medium |
| Limestone Lease/Auction Risk | Low | Existential | 30+ yr leases; Diversified mines; R&D | Low |
| Coal/Petcoke Supply Disruption | Medium | 200–400 | Multi-port/source; 30-day stock; AFR flex | Medium |
| Monsoon Disruption | Annual (High Q2) | 150–250 | Pre-monsoon stock; Alternate routes | Medium |
| ESG Regulation/Carbon Tax | Rising | 200–500 (by 2030) | SBTi; AFR; Green power; Clinker factor ↓ | Medium-High |
| Talent/Driver Shortage | Rising | 100–200 | Driver academies; Rest facilities; Automation | Medium |

### 9.2 Strategic Recommendations — Investment Logic

| # | Initiative | Theoretical Basis | Target | Investment | Payback/ROI Logic |
|---|------------|-------------------|--------|------------|-------------------|
| 1 | **Rail 30% via DFC + Wagons** | Modal shift economics (₹0.75 vs ₹2.2/t-km) | 30% by FY30 | ₹2,500 Cr | 1% shift = ₹180 Cr/yr; 9% shift = ₹1,620 Cr/yr |
| 2 | **EV Fleet 2,000 by 2030** | TCO parity (2026); Scope 3 reduction | 50% <300km by FY28 | ₹3,000 Cr | ₹400 Cr/yr opex savings at scale |
| 3 | **Digital Twin (Daily Re-solve)** | Control Tower Level 4; Prescriptive analytics | Lead <330 km; Cost <₹1,050/t | ₹150 Cr | Compounds forever; 50+ data scientists |
| 4 | **Fly Ash/Slag Equity JVs** | Resource Dependence Theory | 40 MT FA; 15 MT Slag | ₹1,500–2,000 Cr | Locks 15+ yr zero-cost supply |
| 5 | **Logistics as a Service (LaaS)** | Core Competency Monetization | ₹500 Cr revenue by FY29 | ₹200 Cr | 15–20% asset utilization uplift |

---

## 10. KEY FORMULAS & CALCULATION TEMPLATES

### 10.1 Logistics Cost Calculation
```
Logistics Cost (₹/t) = [Road km × ₹2.2 + Rail km × ₹0.75 + Sea km × ₹0.40] + Handling + Terminal
```
**UltraTech Q2 FY27:** 358 km avg lead × weighted modal rate ≈ ₹1,136/t

### 10.2 Lead Distance Savings
```
Savings (₹/t) = ΔLead (km) × Marginal Freight Rate (₹/t-km)
Example: 81 km × ₹2.2 = ₹178/t theoretical (actual ₹114/t due to offsetting factors)
```

### 10.3 Blended Cement Contribution Margin
```
CM = Selling Price − [Clinker Factor × Clinker VC + Additive% × Additive VC + Gypsum VC + Grinding VC]
```
**Clinker Multiplier:** Extra cement from 1t clinker saved = 1 / Avg Clinker Factor

### 10.4 Cash Conversion Cycle
```
CCC = DIO + DSO − DPO
Interest-Free Capital = Revenue × (CCC_advantage / 365)
Annual Benefit = Interest-Free Capital × WACC
```

### 10.5 Rail vs Road Break-even Distance
```
Rail Cost = Fixed (terminal + first/last mile) + Variable (₹0.75/t-km × Distance)
Road Cost = Variable (₹2.2/t-km × Distance)
Break-even ≈ 300–400 km (depending on terminal costs)
```

### 10.6 Fleet TCO (Annualized)
```
Annual TCO = (Capex × CRF) + (Energy + Maint + Driver+Ins) × Annual km
CRF (Capital Recovery Factor) = r(1+r)^n / [(1+r)^n − 1]  [r=WACC, n=years]
```

### 10.7 Network Optimization Value
```
Annual Savings = Σ (Volume_ij × ΔCost_ij) across all re-optimized lanes
UltraTech: 81 km lead reduction × 145 MT × ₹2.2 ≈ ₹2,500 Cr/yr cumulative (over 6 years)
```

### 10.8 Safety Stock (Demand Uncertainty)
```
SS = Z-score × σ_daily_demand × √Lead_Time_days
Cement: Z=1.65 (95% service); σ_demand high in monsoon; L=3–5 days (depot)
```

### 10.9 Risk Pooling Benefit
```
Total SS (Centralized) = Σ SS_i / √n  (for n locations with equal demand variance)
Benefit = 1 − 1/√n  →  n=4 → 50% reduction; n=9 → 67% reduction
```

### 10.10 Modal Shift Savings
```
Savings = Volume_shifted (MT) × Distance (km) × (Road_Rate − Rail_Rate) (₹/t-km)
Example: 10 MT × 600 km × (2.2 − 0.75) = ₹8,700 Cr/yr
```

---

## QUICK REFERENCE: ULTRATECH KEY NUMBERS (Q2 FY27)

| Metric | Value | Significance |
|--------|-------|--------------|
| **Domestic Capacity** | 204.7 MTPA | India's largest |
| **Sales Volume (FY26)** | ~145 MT | Market leader |
| **Capacity Utilization** | 79% (FY26), 81% (Q1 FY27) | Best-in-class |
| **Blended Cement Share** | >85% | Clinker factor 0.64 |
| **Logistics Cost** | ₹1,136/t | Industry lowest (~15–20% below avg) |
| **Avg Lead Distance** | 358 km | Down from 439 km (FY21) |
| **Modal Mix** | 77% Road / 21% Rail / 2% Sea | Rail constrained |
| **Direct Dispatch** | 61% | Saves ₹380/t vs depot route |
| **UBS Stores** | 6,289 | 66% trade wallet share |
| **CCC** | −107 days | Self-funding model |
| **CO₂ Intensity** | 515 kg/t | SBTi target <450 |
| **AFR (TSR)** | 7.5% | Target 15% |
| **EV Fleet** | 250+ | Target 2,000 by 2030 |

---

*End of Theoretical Notes — Use for concept revision, framework recall, and interview answer structuring.*