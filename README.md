# Power Plant Dispatch Planning Tool

A lightweight Python web application prototyping a time-resolved power plant dispatch simulator for a realistic German supply area. Developed for the course *Sustainable Energy Systems* (Master Automation & IT, TH Köln, Campus Gummersbach).

The tool is framed from the perspective of an **energy service provider** (utility/supplier holding consumer and generator contracts and trading on electricity markets), while treating grid operator (TSO) balancing energy as an external mechanism triggered whenever actual demand or generation deviates from plan. Detailed electrical grid topology and power flow calculations are out of scope.

---

## Repository Structure

```text
dispatch_scheduler/
├── AGENTS.md                        # Guidelines and guardrails for AI coding agents
├── README.md                        # Project overview (this file)
└── docs/
    ├── README.md                    # Team guide for dividing and writing specifications
    ├── project_assignment.md        # Original course assignment and requirements
    ├── functional_requirements.md   # High-level breakdown into 7 work packages + TODOs
    └── specs/
        └── _template.md             # Reusable template for implementation specs
```

*(Planned once specs are finalized: `src/` for Python modules & web app, `data/` for datasets/fixtures, and `tests/` for verification tests.)*

---

## Documentation

This project follows a **spec-driven development** approach, breaking the requirements down into focused, implementation-ready specifications before writing code. See [docs/README.md](./docs/README.md) for the documentation layout, team workflow, and spec-writing guidelines.

---

## Setup & Running

*Implementation has not started yet. Once the Python environment, dependencies, and web framework are chosen, installation, run, and test commands will be documented here.*
