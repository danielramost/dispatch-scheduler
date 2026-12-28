# Spec [ID]: [Short Descriptive Title]

- **Parent Requirement:** [e.g., FR 1 — Supply Area & Electricity Demand](../functional_requirements.md#1-supply-area--electricity-demand-load-profile)
- **Owner:** [Teammate Name]
- **Status:** Draft | Ready for Implementation | In Progress | Done
- **Depends On:** [Other Spec IDs, or "None"]

---

## 1. Description & Goal

<!-- Explain in plain language what problem this spec solves, what part of the simulator it covers, and why it is needed. -->

---

## 2. Scope

**In Scope:**
- [Concrete item 1]
- [Concrete item 2]

**Out of Scope:**
- [Anything explicitly handled by another spec or deferred to later — keeps AI agents from overbuilding]

---

## 3. Inputs

<!-- List every dataset, file, configuration parameter, or Python object this module expects. Include units, time resolution, and source. -->

| Input | Source / Producer | Format / Type | Units & Time Resolution | Notes |
| :--- | :--- | :--- | :--- | :--- |
| e.g., Raw annual demand | Public source / Spec 01a | CSV / SQLite | MWh, 15-min | Reference year 2023 |

---

## 4. Outputs

<!-- Define the exact artifacts, data schemas, Python function/class interfaces, or charts this spec must produce. -->

| Output | Consumer(s) | Format / Interface | Units & Time Resolution | Notes |
| :--- | :--- | :--- | :--- | :--- |
| e.g., Baseline load profile | Market Dispatch (FR 3), UI (FR 7) | Parquet / Python function `get_load(start, end)` | MW, 15-min | 35,040 rows for 1 year |

---

## 5. Domain Rules, Logic & Data Sources

<!-- Describe the calculations, rules, edge cases, and assumptions the implementation must follow. Cite public sources clearly. -->

- **Core Logic / Formulas:**
  - ...
- **Key Assumptions:**
  - ...
- **Data Sources & References:**
  - ...
- **Edge Cases to Handle:**
  - e.g., Leap years / DST clock changes, missing values, zero solar output at night.

---

## 6. Technical & Implementation Notes (For AI Agents)

<!-- Practical guidance for the developer or AI coding agent implementing this spec. -->

- **Target Module / File Path:** `src/...` (TBD if not yet structured)
- **Preferred Libraries:** e.g., `pandas`, `sqlite3`, `plotly`
- **Constraints / Conventions:** e.g., keep code modular and readable; no hardcoded absolute paths; document assumptions in docstrings.

---

## 7. Definition of Done (Verification)

<!-- Concrete checks that must pass before this spec is considered complete. -->

- [ ] All listed outputs are generated in the agreed format and units.
- [ ] Sanity checks / unit tests pass (e.g., total yearly load sums to ≥ 5,000 GWh; no negative demand; no missing timestamps).
- [ ] All data sources and assumptions are documented.
- [ ] Output integrates cleanly with downstream spec(s) (or verified with mock inputs if downstream is not ready yet).

---

## 8. Research TODOs & Open Questions

<!-- Use this while studying the topic. Resolve and remove open questions before setting Status to "Ready for Implementation". -->

- [ ] [Question or reading item to settle before implementation]
