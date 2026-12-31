<img src="images/cover.png" alt="Journey Bunny. A fleet allocation dashboard with a port map of vessels, cargoes and routes, supported by four tools: Fleet Allocation, Rates and Offers, Vessel Leaderboard and Single Voyage." width="100%">

# Fleet & Freight Decision Support Tool

**Supply Chain Industrial Project (Cargill Ocean Transportation)**

JourneyBunny is a web app designed to help freight traders maximise fleet returns, evaluate freight and hire rates, justify vessel choices and determine when changing market conditions warrant re-planning.

| | |
|:--|:--|
| **Period** | Sep 2026 – Dec 2026 |
| **Role** | Team Lead |
| **Team** | 6 members |
| **Tech stack** | Python, SciPy (HiGHS), FastAPI, React, TypeScript |
| **Source code** | Private; this repository documents the project as a portfolio case study |

## Problem Context

Freight traders need to decide which vessels should carry which cargoes and at what rates, while fulfilling existing cargo commitments and accounting for vessel constraints. The most profitable vessel for an individual cargo is not necessarily the best choice for the entire fleet. Fuel prices, port delays and market rates can further change the optimal allocation.

The challenge was not just identifying the best fleet plan, but enabling traders to understand why it is recommended, compare alternatives and know when to reconsider it.

## Approach

Led a 6-member team to develop JourneyBunny, translating Cargill's open-ended brief into four key decision-making questions and structured the platform around four interconnected tools, supported by a dashboard that guides traders through the planning workflow.

## What It Does

| Tool | Key question | How it supports traders |
|:--|:--|:--|
| **Fleet Allocation** | Which vessels should carry which cargoes? | Identifies the most profitable feasible fleet plan while fulfilling cargo commitments. Traders can override an allocation and see the resulting changes to the entire fleet. |
| **Rates & Offers** | What freight and hire rates should I use? | Derives market-backed rates with supporting evidence, evaluates cargo opportunities against target margins and calculates the minimum freight or maximum hire traders could negotiate. |
| **Vessel Leaderboard** | Which vessel is best for a particular cargo, and why? | Ranks feasible vessels, explains rejected alternatives and breaks down differences in freight revenue, fuel and hire costs to justify vessel choices. |
| **Single Voyage** | Is a particular voyage worth pursuing? | Evaluates individual vessel–cargo combinations, including voyage feasibility, costs, expected returns and sensitivity to changing assumptions. |

Scenario analysis connects the individual voyage and fleet-level decisions, pinpointing when fuel prices or port delays would warrant a change in plan. Saved runs allow traders to compare alternative plans under different assumptions.

### Supporting workflows

- Extended the team's interactive port map with a drag-and-drop route builder, allowing traders to select vessels and cargoes visually and explore voyage routes, costs and vessel rankings for each cargo.
- Designed side-by-side comparisons of saved fleet plans, voyages and vessel rankings, highlighting differences in inputs and results.
- Integrated the team's BunnyGPT assistant into the dashboard to make existing analytical results easier to explore through natural-language questions.

## How It Works

```mermaid
flowchart TD
    A[Vessel, cargo and market data] --> B[Voyage calculations and feasibility checks]
    B --> C[Fleet optimisation]
    B --> D[Voyage and vessel comparison]
    C --> E[Recommended fleet plan]
    E --> F[Alternative allocations and scenario analysis]
    D --> F
```

### Fleet optimisation and explainable recommendations

Developed the Python voyage calculation engine to evaluate each vessel–cargo combination against cargo weight, port draft limits and loading windows. Feasible voyages are evaluated using revenue, fuel, charter hire and other modelled costs.

Formulated fleet allocation as a mixed-integer linear programme (MILP), maximising total voyage contribution while ensuring that committed cargoes are fulfilled and each vessel is allocated at most once. The optimiser evaluates allocations collectively rather than selecting the best vessel for each cargo in isolation.

Recognised that vessel rankings alone do not explain the commercial implications of a choice. Developed tools to compare competing vessels cost by cost, flag close calls and quantify how overriding one allocation affects fleet-wide profitability.

### Market-backed rate estimation

The initial pricing approach estimated missing freight rates from voyage costs. This made the profitability assessment dependent on prices derived from our own cost assumptions.

Reworked the approach to anchor freight and hire estimates to market benchmarks, using comparable routes or broader market references when direct evidence was unavailable. Each estimate is accompanied by its source and an evidence level. Compared market rates against break-even and target-margin rates to help traders distinguish commercially attractive cargoes from those with limited margins.

### Scenario analysis

Rather than simply presenting a revised plan after changing fuel prices or delays, the platform identifies approximate switching points at which the preferred vessel or fleet allocation changes. Traders can compare the original and revised plans to understand the profitability impact of re-planning.

## My Contributions

- Led product scoping, feature prioritisation, task allocation and integration across the team.
- Developed the voyage calculation engine, fleet optimiser, rate estimation methodology and rate calculator.
- Designed the dashboard, alternative allocation and comparison workflows, extended the scenario analysis and built the drag-and-drop route builder.
- Migrated the prototype to React and FastAPI, integrated the team's work and prepared the final documentation and handover.

## Results & Validation

- Delivered a working decision support prototype that brings fleet planning and individual voyage evaluation into one integrated platform.
- Identified a proven-optimal fleet allocation earning approximately 2.5% more contribution than selecting the best available vessel for each cargo in sequence, using the same assumptions on the synthetic coursework case.
- Matched all 25 figures in the worked voyage validation example within tolerance. All 856 automated Python and frontend tests passed in the recorded validation.
- Simplified the fleet planning workflow from 6 actions to 2 in an automated walkthrough.

## Limitations & Next Steps

The prototype uses synthetic case data and estimated market rates, and plans one voyage per vessel. Its recommendations depend on the underlying assumptions. Live market data, rolling multi-voyage planning and testing with freight traders would be valuable next steps. The results above are prototype validation, not measured commercial gains or client adoption.

[Back to my portfolio](https://github.com/joshualee123456)
