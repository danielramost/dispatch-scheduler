# Functional Requirements — Power Plant Dispatch Planning Tool (Draft v0.3)

> **Status:** Early Draft — High-Level Breakdown for Team Division
> **Goal:** Decompose [project_assignment.md](./project_assignment.md) into clear, broad work packages that team members can divide, study, and refine in detail later.
> **Perspective:** A lightweight Python web app prototyped for an **energy service provider** (a utility/supplier that has contracts with consumers, may own power plants or buy from generators, and trades on the power market). The grid operator (TSO) is treated as an external actor that steps in automatically whenever balancing power is needed.
> **Out of Scope:** Detailed power grid layout/topology and electrical power flow calculations.

---

## 0. Shared Basics (Team-Wide)

Before coding starts, the team only needs a few shared conventions so everyone's parts fit together later:
- **Time step & period:** 1 full representative year (initial target: 15-minute intervals, matching German standards — to be confirmed once everyone studies their data).
- **Same reference year:** Load data, weather/renewable data, and market data (if historical) should come from the same year so seasons and weather line up.
- **Simple data handoff:** Each part should save or return data in a simple, agreed format (e.g., CSV, SQLite, or Python tables/DataFrames).

---

## 1. Supply Area & Electricity Demand (Load Profile)

**What it covers:**
- Pick a realistic German supply area (a large city, region, or municipal utility area) using at least **~5,000 GWh of electricity per year**.
- Collect consumption data from reliable public sources (grid operators, municipal utilities, official statistics, or energy portals).
- Turn the yearly consumption into a **time-resolved load curve** over one year showing how demand changes across seasons, days of the week, and hours of the day.
- Store the curve in a simple queryable format (database or structured dataset) that can return demand for any chosen time window and can be adjusted later for scenarios.

**Expected Outputs:**
- Documented supply area profile + cited public dataset.
- Visualizable 1-year load curve + queryable demand dataset (or Python loader).

**TODOs:**
- [ ] Pick the exact German supply area (≥ ~5,000 GWh/year) and verify a reliable public data source.
- [ ] Learn how electricity load profiles work (seasonal, weekly, daily, and holiday patterns).
- [ ] Confirm with the team whether 15-minute or hourly data is practical with the chosen data source.
- [ ] Check what tweaks the Scenarios part will need (e.g., adding demand spikes or EV charging).
- [ ] Write down all data sources and any scaling assumptions clearly.

---

## 2. Power Plants & Generation Models

**What it covers:**
- Research the real mix of power plants serving the selected area.
- Make sure all required plant types are included (if the local area is missing some, add them using realistic German proportions):
  - Home/residential solar (PV)
  - Solar parks
  - Wind parks
  - Conventional thermal plants (e.g., gas, coal)
  - Renewable thermal plants (e.g., biomass, biogas)
- Model how much power each plant type can produce over one year:
  - **Thermal plants:** Model representative plants with realistic stability, planned maintenance windows, and technical availability.
  - **Solar & wind:** Model weather-dependent generation curves matched to the same year as the demand data.
- Gather basic physical/technical specs per plant (capacity, efficiency, availability, operating limits).

**Expected Outputs:**
- List of selected power plants/types, their capacities, shares of total generation, and basic technical specs.
- 1-year generation / technical availability curves per plant type/unit.

**TODOs:**
- [ ] Look up public German power plant registries (e.g., BNetzA / MaStR) and the current German electricity generation mix.
- [ ] Learn what "technical availability" and typical yearly maintenance schedules look like for thermal plants.
- [ ] Learn how weather data translates into solar and wind output, and find a matching public weather/renewable dataset for the chosen reference year.
- [ ] Verify with the Market/Dispatch teammate which technical numbers they need (e.g., efficiency, minimum power, ramp speed).

---

## 3. Market Dispatch, Merit Order & Economics ("Make or Buy")

**What it covers:**
- Decide which power plants run at each time step using the **merit order** principle (cheapest available power plants are used first to cover demand) and visualize both the merit order and the resulting dispatch.
- Represent the key electricity market timeframes and contracts in a clear, understandable way:
  - Long-term contracts (fixed ahead of time)
  - Day-ahead planning (scheduling for the next day)
  - Intraday adjustments (same-day updates)
  - Spot market buying and selling
  - Bilateral or peer-to-peer supply contracts
- Model the **"make or buy"** decision: given fixed long-term contracts and day-ahead market prices, decide whether to run own plants, buy electricity from the market, or sell extra electricity when there is a surplus.
- Calculate a **1-year economic overview** for the power plants (costs, revenues, and overall financial result).

**Expected Outputs:**
- Dispatch logic (merit order + make-or-buy across market timeframes).
- Merit-order chart, time-resolved dispatch schedule, and 1-year economic summary.

**TODOs:**
- [ ] Read up on the **merit order** principle and what drives a plant's running cost (fuel, CO₂ cost, variable maintenance).
- [ ] Learn the difference between long-term contracts, day-ahead market, intraday market, spot market, and bilateral/peer-to-peer agreements.
- [ ] Study how "make or buy" works for a power supplier or plant operator (and how surplus electricity is sold).
- [ ] Decide where electricity market prices come from (calculated from our own merit order, taken from historical German day-ahead data, or both).
- [ ] Agree with the Generation teammate on the exact plant data needed to compute costs and 1-year profitability.

---

## 4. Balancing Energy (Control Power) & Unexpected Deviations

**What it covers:**
- Model what happens when actual demand or generation differs from what was planned ahead of time (for example: demand forecast errors, sudden peaks, supplier non-delivery, or unexpected drops in wind/solar).
- Clearly show the difference between **planned dispatch** (scheduled in advance) and **activated balancing energy** (backup power supplied by the grid operator/TSO to keep the system balanced).
- Help the service provider estimate when balancing energy is triggered and what financial risk/cost those mismatches create.

**Expected Outputs:**
- Logic that compares planned schedule vs. actual delivery and computes required balancing energy and estimated imbalance cost.
- Clear explanation and visualization separating planned dispatch from activated balancing energy.

**TODOs:**
- [ ] Learn what **balancing energy / control energy** (*Regelenergie*) is and why the TSO activates it.
- [ ] Understand the difference between planned schedules (*Fahrpläne*) and real-time deviations.
- [ ] Research how imbalances are priced/billed to an energy service provider.
- [ ] Check with the Market/Dispatch teammate where intraday adjustments stop and TSO balancing begins.

---

## 5. Legal & Regulatory Framework (EnWG)

**What it covers:**
- Reflect the core ideas of the German Energy Industry Act (**EnWG**) in the simulator's assumptions and final discussion (no deep legal analysis needed).
- Focus on:
  - Security of electricity supply
  - Market roles (generators, service providers/suppliers, grid operators/TSOs)
  - Balancing responsibility (who pays/is responsible when supply ≠ demand)
  - Basic rules of system operation

**Expected Outputs:**
- Short summary of regulatory assumptions documented in the project and reflected consistently in the tool's roles and logic.

**TODOs:**
- [ ] Read a high-level summary of the German **EnWG** (focus on purpose/security of supply, market roles, and balancing responsibility).
- [ ] Verify that our simulator's framing (service provider dispatching/trading vs. TSO providing balancing energy) aligns with German rules.
- [ ] Check if any renewable priority or feed-in rules should be noted as simplifying assumptions.

---

## 6. Simulation Scenarios

**What it covers:**
- Apply the simulator to test and compare at least four required cases:
  1. **Normal operation:** One representative baseline year.
  2. **Demand peaks:** Planned or unplanned spikes in electricity consumption.
  3. **Weather-related generation drops:** E.g., low solar (PV) output on a summer day.
  4. **Future scenario (at least one):** Electric vehicle (EV) integration, battery storage integration, or a system with a very high share of renewables.

**Expected Outputs:**
- Configurable scenario definitions and comparative results showing how dispatch, costs, and balancing energy change in each case.

**TODOs:**
- [ ] Decide realistic test parameters for the demand peak and bad-weather scenarios (how large, how long, which season/day).
- [ ] Choose which future scenario(s) the group wants to model (EVs, batteries, or very high renewables — note that batteries add charge/discharge tracking over time).
- [ ] Coordinate with the Demand and Generation teammates so scenarios can be switched on easily without rewriting raw data.

---

## 7. Lightweight Web Application & System Integration

**What it covers:**
- Wrap all modules into a simple, lightweight Python web app for running simulations and inspecting results.
- Allow a user to pick a scenario, inspect inputs, run the dispatch simulation, and view clear charts (load profile, generation curves, merit order, dispatch over time, balancing energy, and 1-year economics).

**Expected Outputs:**
- Working lightweight Python web interface connected to the underlying simulation modules.

**TODOs:**
- [ ] Agree on a lightweight Python web tool (e.g., Streamlit, Dash, or a simple web backend + frontend).
- [ ] Define a minimal shared data interface between all teammates' Python modules so integration is smooth.
- [ ] Sketch the key screens and charts required by [project_assignment.md](./project_assignment.md).
