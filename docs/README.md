# Documentation & Spec-Driven Workflow

This folder organizes all requirements and specifications for the **Power Plant Dispatch Planning Tool**. We follow a lightweight **spec-driven workflow** so team members can study and divide work independently, agree on clean interfaces, and hand well-defined specs to AI coding agents for implementation.

---

## How the Documents Fit Together

1. **[project_assignment.md](./project_assignment.md)** — The professor's original assignment (source of truth for course scope and deliverables).
2. **[functional_requirements.md](./functional_requirements.md)** — Our plain-language decomposition of the assignment into **7 broad Functional Requirements (FRs)**, each with rough outputs and research TODOs.
3. **[specs/](./specs/)** — Detailed, implementation-ready **Specifications**. Each spec focuses on one concrete deliverable and serves as the blueprint/prompt for implementing and verifying that piece.

---

## How to Write Specs (Step-by-Step for Teammates)

1. **Claim a Functional Requirement:** Pick one of the 7 sections in [functional_requirements.md](./functional_requirements.md).
2. **Study & Research First:** Work through that section's **TODOs** to learn the domain concepts, identify public data sources, and understand what calculations or outputs are needed.
3. **Split Into Focused Specs (One Spec = One File):**
   - A broad Functional Requirement should usually be broken into **multiple smaller spec files**, each solving one clear part of the problem.
   - Keep each spec in its **own file** so it stays focused, avoids Git conflicts, and can be handed cleanly to an AI agent.
   - If a requirement is small (e.g., FR 5 — EnWG Legal Framework), a single spec file is completely fine.
4. **Copy the Template:** Start every new spec from [specs/_template.md](./specs/_template.md) and fill in:
   - **Description & Goal** (plain language — what problem it solves)
   - **Scope** (what is *In Scope* and *Out of Scope*)
   - **Inputs & Outputs** (exact formats, units, time resolution, and producer/consumer)
   - **Domain Rules, Logic & Data Sources** (formulas, assumptions, edge cases, citations)
   - **Technical & Implementation Notes** (helpful hints for the AI agent)
   - **Definition of Done** (concrete checks to prove the implementation works)
5. **Sync Interfaces With Teammates:** Check that your **Outputs** match the **Inputs** expected by the next module in the pipeline.
6. **Mark Ready:** Once open questions in Section 8 are resolved, change the spec header status from `Draft` to `Ready for Implementation`.

---

## File Naming Convention (`docs/specs/`)

Keep spec files flat inside `docs/specs/` using numeric prefixes that match the section numbers in [functional_requirements.md](./functional_requirements.md):

- **Multiple specs under one FR:** `01a_supply_area_data.md`, `01b_load_profile_model.md`, `03a_merit_order.md`, `03b_make_or_buy.md`
- **Single spec for an FR:** `05_enwg_framework.md`

This makes it immediately clear which requirement each spec belongs to and in what order modules connect.

---

## Shared Project Conventions

To make sure everyone's modules connect cleanly later, follow these baseline conventions (and update them here if the team agrees on changes):

- **Time Horizon & Resolution:** 1 full representative year; initial target is **15-minute intervals** (35,040 steps/year).
- **Shared Reference Year:** Load data, weather/renewable generation data, and any historical market price data must use the **same historical year** so seasons and weather line up.
- **Standard Units:**
  - Power: `MW` (or `kW` only if explicitly noted)
  - Energy: `MWh` (or `GWh` for annual summaries)
  - Prices / Marginal Costs: `€/MWh`
  - Financial Totals: `€`
  - Always state units explicitly in table headers, schemas, and code.
- **Transparency:** Cite all public data sources and document every assumption or scaling factor clearly.
- **Explicitly Out of Scope:** Detailed electrical grid topology and AC/DC power flow calculations.
