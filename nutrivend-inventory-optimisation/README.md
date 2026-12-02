# VendingIQ — Nutrivend-inspired inventory optimisation

Independent portfolio project, November 2026. Not affiliated with Nutrivend. All operational data are synthetic.

## Business problem
Vending operators need enough stock to meet customer demand without tying up space in products that may expire. They also need to decide which machines to visit when servicing budgets and vehicle capacity are limited.

## What I built
A React interface with a Python/FastAPI analytics backend and a SQLite-based local operations workflow. The project includes a simple refill calculator, demand forecasting, stock and expiry analysis, comparisons of replenishment policies, budget and van-capacity planning, and a workflow for recording planned, packed and actual deliveries. A CSV adapter and validated JSON feed contract allow authorised stock exports to be used in the simple planner; no company systems are connected.

## Results — synthetic scenario v2
Frozen 15 November 2026, seed 42. The saved baseline analytics summary records:

| Metric | Result |
| --- | ---: |
| Simulated records | 180,000 |
| Fictional machines / gym sites | 100 / 100 |
| Product types | 10 |
| Units demanded | 358,183 |
| Units sold | 356,340 |
| Unmet demand | 1,843 |
| Estimated missed sales revenue | £4,961.70 |
| Demand fulfilled | 99.49% |

These are baseline simulation outputs, not improvements achieved by the tool, actual company losses or realised savings. The baseline omits expiry and uses scheduled immediate refills; the separate policy comparisons use different assumptions. Gross sales receipts are not profit.

## A simple example
If customers want three protein shakes per day, twelve are in stock and the next visit is in seven days, the simple calculator recommends adding nine units, assuming sufficient shelf life and capacity. This covers an expected 21 units of demand.

## Technology and limitations
Python, FastAPI, React, Vite, SQLite, CSV/JSON, seven-day moving-average forecasts and resource-constrained planning. The current frontend entry point is the simple dashboard; other modules are retained in the source archive. No live telemetry, production authentication, or validated company-specific forecasts. Public business context: [Nutrivend](https://nutrivend.co.uk/).

## Source availability
This page is a project case study. The application source archive and screenshots have not yet been uploaded to this repository.
