<img src="images/cover.png" alt="JourneyBunny. A fleet allocation dashboard with a port map of vessels, cargoes and routes, supported by four tools: Fleet Allocation, Rates and Offers, Vessel Leaderboard and Single Voyage." width="100%">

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

Freight traders need to decide which vessels should carry which cargoes and at what rates, while fulfilling existing cargo commitments and accounting for vessel constraints. The most profitable vessel for an individual cargo is not necessarily the best choice for the entire fleet. Changes in fuel prices, port delays and market rates can further affect the optimal allocation.

The challenge was not just identifying the best fleet plan, but enabling traders to understand why it is recommended, compare alternatives and know when to reconsider it.

## Approach

Led a 6-member team to develop JourneyBunny, translating Cargill's open-ended brief into four key decision-making questions and structuring the platform around interconnected tools:

- **The Plan:** Which fleet plan covers every committed cargo and earns the most?
- **Why:** Why is the recommended vessel preferred, and how close is the next best alternative?
- **Rates:** What freight and hire rates should traders use?
- **What If:** When would changing fuel prices or delays warrant re-planning?

Designed two primary planning tools that collectively address the four questions, supported by two tools for detailed analysis of individual cargoes and voyages. Traders can start with the fleet plan and investigate specific recommendations when a closer examination is needed.

```mermaid
flowchart TD
    H[Dashboard] --> F[Fleet Allocation]
    H --> R[Rates and Offers]
    R -->|Applied rate set| F
    F -->|Investigate a cargo| L[Vessel Leaderboard]
    F -->|Investigate a voyage| V[Single Voyage]
    L --> V
    H --> M[Fleet and Cargo Map]
    F --> C[Compare Runs]
    L --> C
    V --> C
    H --> B[BunnyGPT]
```

Refined the interface around the trader's decision-making process after internal walkthroughs revealed that the early prototype was difficult to navigate. Introduced a dashboard with an overview of the fleet plan, shortcuts to the tools and saved runs, establishing a clear starting point for traders.

## What It Does

| Tool | Question | How it supports traders |
|:--|:--|:--|
| **Fleet Allocation** | How do I fulfil cargo commitments and maximise fleet returns? | Identifies the optimal feasible fleet plan, explains close calls, allows allocation overrides and identifies when to re-plan. |
| **Rates & Offers** | What freight and hire rates should I use? | Provides market-backed estimates with supporting evidence and compares them with break-even and target-margin rates. |
| **Vessel Leaderboard** | Which vessel is best for each cargo, and why? | Ranks feasible vessels, explains rejected pairings and compares the factors driving profitability. |
| **Single Voyage** | What does a particular voyage earn? | Calculates voyage economics, identifies suitable loading quantities and speeds, and assesses sensitivity to changing assumptions. |

## How It Works

### 1. Fleet Allocation – optimise the whole fleet

**Trader's workflow.** Select available vessels and cargoes, apply a rate set and generate a recommended fleet plan. Review close calls, compare vessel alternatives and override recommendations when other commercial considerations warrant a different allocation.

**Analytical approach.** Formulated fleet allocation as a mixed-integer linear programme (MILP), maximising total voyage contribution while fulfilling committed cargoes and ensuring each vessel is allocated at most once.

Recognised that ranking vessel–cargo pairs individually can lead to a suboptimal fleet plan. Consider the following fictional contributions (in thousands of dollars):

| | Cargo A | Cargo B |
|:--|--:|--:|
| Vessel 1 | 100 | 90 |
| Vessel 2 | 98 | 50 |

Choosing Vessel 1 for Cargo A because it earns the most individually leaves Vessel 2 for Cargo B, yielding 150 in total. Assigning Vessel 2 to Cargo A and Vessel 1 to Cargo B instead yields 188.

*Illustrative example only; not Cargill's data or project results.*

This is why the optimiser evaluates allocations jointly rather than choosing the highest-ranked vessel for each cargo in sequence.

**Explainable recommendations.** Designed a close-call workflow that compares the preferred and next-best vessels, breaks down their differences in contribution and highlights cases where the returns are similar. If a trader overrides a recommendation, the platform fixes the chosen vessel–cargo assignment and re-optimises the remaining fleet, quantifying the overall impact rather than showing only the individual voyage difference.

### 2. Rates & Offers – establish commercially defensible rates

**Trader's workflow.** Select, edit or save market rate sets and apply them consistently across the platform. Evaluate cargo opportunities by comparing market freight rates against the minimum rates required to cover costs and achieve target margins.

**Analytical approach.** Identified a limitation in our initial method of estimating missing freight rates from voyage costs: evaluating profitability using prices derived from those same costs creates circular reasoning.

Reworked the methodology to anchor freight and hire estimates to market benchmarks. Used direct route evidence where available, comparable route earnings where appropriate and broader market references when necessary. Each estimate is accompanied by its source and an indication of the strength of evidence.

Retained voyage costs as a separate commercial check. Comparing market rates with calculated break-even and target-margin rates allows traders to identify cargo opportunities with attractive margins and establish the minimum freight or maximum hire they could negotiate.

### 3. Vessel Leaderboard – justify vessel choices

**Trader's workflow.** Select a cargo and ranking metric, then compare feasible vessels. Investigate why one vessel is preferred, why other pairings are infeasible and what could change the ranking.

**Analytical approach.** Used the shared voyage calculation engine to evaluate vessel–cargo combinations at suitable loading quantities and operating speeds. Ranked the results by contribution or time charter equivalent (TCE), recognising that total voyage returns and returns per day answer different commercial questions.

Developed comparative cost breakdowns showing how freight revenue, charter hire, fuel and other costs contribute to the difference between vessels. This allows traders to understand which factors drive the recommendation, rather than relying solely on the ranking.

### 4. Single Voyage – assess the economics of a voyage

**Trader's workflow.** Select a vessel and cargo, review the route and evaluate expected voyage returns. Adjust assumptions to explore different operating choices and market conditions.

**Analytical approach.** Developed a shared Python voyage calculation engine that underpins fleet optimisation, vessel rankings and individual voyage assessment.

```mermaid
flowchart TD
    A[Vessel and cargo inputs] --> B[Evaluate candidate quantities and speeds]
    B --> C[Check cargo weight, draft and loading window]
    C -->|Infeasible| D[Explain rejected pairing]
    C -->|Feasible| E[Calculate voyage duration and fuel consumption]
    E --> F[Calculate freight revenue and voyage costs]
    F --> G[Calculate TCE and contribution]
    G --> H[Individual voyage assessment]
    G --> I[Vessel ranking and fleet optimisation]
```

The engine calculates voyage duration across ballast, waiting, loading, laden sailing and discharge stages, then evaluates fuel consumption, freight revenue, commissions, port costs and charter hire. A shared calculation methodology ensures that individual voyage assessments and fleet recommendations use consistent assumptions.

### Scenario analysis – determine when to re-plan

Recognised that a revised profit estimate alone does not tell traders whether their fleet plan should change.

Designed scenario analysis to recalculate vessel rankings and fleet allocations as fuel prices or delays change. The platform identifies approximate switching points where an alternative vessel or fleet allocation becomes preferable.

For an individual cargo, traders can examine changes in the preferred vessel and the reasons for the switch. At fleet level, the optimiser accounts for knock-on changes to other cargo assignments, allowing traders to compare revised plans with the original recommendation.

### Supporting workflows

- **Interactive port map:** Extended the team's map with a drag-and-drop route builder, allowing traders to select vessels and cargoes visually, explore voyage routes and inspect costs and vessel rankings.
- **Compare Runs:** Designed side-by-side comparisons of saved fleet plans, voyages and vessel rankings, highlighting differences in assumptions, costs and returns.
- **BunnyGPT:** Integrated the team's assistant to help traders explore existing analytical results through natural-language questions. It is an optional interface to the analysis, rather than a replacement for the optimiser.

## Key Design Decisions

| Challenge | Refinement |
|:--|:--|
| Ranking voyages individually overlooked the effect on other cargo assignments. | Optimised the fleet jointly and recalculated fleet-wide impacts of allocation overrides. |
| Estimating freight from voyage costs created circular reasoning. | Anchored rates to market evidence and separated price estimation from cost checks. |
| A ranking alone did not explain why a vessel was preferred. | Introduced close-call alerts, comparative cost breakdowns and alternative allocations. |
| Changing market conditions may affect different vessels in different ways. | Designed scenario analysis to identify when recommendations change. |
| The early prototype was difficult to navigate. | Reorganised the application around the four trader questions, introduced a dashboard and migrated to React and FastAPI. |

## My Contributions

- Led product scoping, feature prioritisation, task allocation and integration across the team.
- Developed the voyage calculation engine, fleet optimiser, rate estimation methodology and rate calculator.
- Designed the dashboard, alternative allocation and comparison workflows, extended scenario analysis and built the drag-and-drop route builder.
- Migrated the prototype to React and FastAPI, coordinated integration and prepared the final documentation and handover.

## Results & Validation

- Delivered a working decision support prototype that brings fleet planning, market rate assessment and individual voyage evaluation into one integrated platform.
- Identified a proven-optimal fleet allocation earning approximately 2.5% more contribution than selecting the best available vessel for each cargo in sequence, using the same assumptions on the synthetic coursework case.
- Matched all 25 figures in the worked voyage validation example within tolerance and independently recalculated the selected voyages.
- Passed 856 automated tests covering voyage calculations, feasibility, optimisation, scenario analysis and frontend functionality.
- Reduced the actions needed to generate a fleet plan from 6 to 2 by applying a default market rate set and prioritising fleet planning in the interface. Measured through a scripted walkthrough, not a study with freight traders.

These findings establish prototype performance on the modelled problem, not measured commercial gains or client adoption.

## Limitations & Next Steps

The prototype uses synthetic case data and estimated market rates, plans one voyage per vessel and evaluates switching points by varying one factor at a time. Its recommendations depend on the underlying assumptions.

Live market rates, multi-voyage planning, combined sensitivity analysis and further testing with freight traders would be valuable next steps.

This public case study describes the project's design and methodology. Client-owned data, source code, submission materials and internal screenshots remain private.

[Back to my portfolio](https://github.com/joshualee123456)
