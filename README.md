# Power Plant Dispatch Planning Tool

A lightweight Python web application prototyping a time-resolved power plant dispatch simulator for a realistic German supply area (≥ ~5,000 GWh/year). Developed for the course *Sustainable Energy Systems* (Master Automation & IT, TH Köln, Campus Gummersbach).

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

## Team Workflow

1. Review the course scope in [docs/project_assignment.md](./docs/project_assignment.md).
2. Pick a work package from [docs/functional_requirements.md](./docs/functional_requirements.md).
3. Follow the spec-writing process in [docs/README.md](./docs/README.md) to break your work package into concrete, implementation-ready specs under `docs/specs/`.
4. Use the finalized specs together with [AGENTS.md](./AGENTS.md) to guide implementation with our AI development workflow.

---

## Setup & Running

*Implementation has not started yet. Once the Python environment, dependencies, and web framework are chosen, installation, run, and test commands will be documented here.*
