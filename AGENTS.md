# AGENTS.md — Guidelines for AI Coding Agents

## 1. Project Overview

This repository is a Python-based **Power Plant Dispatch Planning Tool** for a realistic German supply area (≥ ~5,000 GWh/year), built as a lightweight web application for an energy service provider (holding consumer/generator contracts and trading on electricity markets). TSO balancing energy is modeled as an external system mechanism triggered by forecast/delivery deviations.

**Explicitly Out of Scope:** Detailed electrical grid topology and AC/DC power flow calculations.

---

## 2. Repository Map

- `docs/project_assignment.md` — Original course assignment and scope boundaries.
- `docs/functional_requirements.md` — High-level breakdown of the 7 project work packages.
- `docs/README.md` — Team spec-writing rules, file naming, and shared conventions.
- `docs/specs/` — Detailed implementation specs (each based on `docs/specs/_template.md`).
- `src/`, `data/`, `tests/` — Planned implementation, data, and test directories (to be created once specs move to implementation).

---

## 3. Spec-Driven Development Workflow

Follow these rules whenever asked to implement or modify a feature:

1. **Read Before Coding:** Read the target spec in `docs/specs/`, its parent section in `docs/functional_requirements.md`, and any specs listed under `Depends On`.
2. **Respect Spec Readiness:** If a spec's status is `Draft` or it still has unresolved items in `Research TODOs & Open Questions`, clarify with the user before writing production code.
3. **Stay Within Scope:** Implement everything in `In Scope` and strictly avoid building features listed under `Out of Scope`.
4. **Preserve Data Contracts:** Match the exact `Inputs` and `Outputs` (formats, units, time resolution, function/file interfaces) defined in the spec. Do not silently change shared schemas or another spec's files without flagging the impact first.
5. **Verify Definition of Done:** Before finishing, check off and verify every requirement in the spec's `Definition of Done` (including sanity checks and unit tests).

---

## 4. Domain & Data Guardrails

- **Units:** Use `MW` for power, `MWh` for energy (`GWh` for annual totals), `€/MWh` for prices/marginal costs, and `€` for monetary totals. Always make units explicit in column names, variable names, or docstrings.
- **Time Alignment:** Keep all time-series data aligned to the team's shared reference year, interval length (target: 15-minute / 35,040 steps per year), and consistent timezone/DST handling.
- **No Silent Fabrication:** Never invent real-world statistics or claim synthetic numbers are real public data. If mock data is needed for tests before real datasets arrive, place it clearly in test fixtures and label it as synthetic.
- **Data Hygiene:** Do not commit large raw datasets or generated binary artifacts to Git unless explicitly instructed.

---

## 5. Code & Engineering Conventions

- Write clean, modular, readable Python suitable for a multi-student codebase.
- Use relative paths (resolved from project root) or configurable arguments — never hardcode user-specific absolute paths.
- Document key formulas, domain assumptions, and data sources in concise docstrings or comments.
- Include basic unit tests / sanity checks for numerical logic (e.g., energy balance checks, no missing timestamps, no negative demand or capacities).

---

## 6. Build, Run & Test Commands

*Not yet configured — implementation has not started. Update this section with exact virtual environment setup, app launch, linter, and `pytest` commands as soon as the Python project skeleton is created.*
